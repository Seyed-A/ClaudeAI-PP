

# Claude Pi Voice Assistant — Full Setup Guide

## Overview
Your PC listens for "hey Claude", transcribes your voice, sends it to your Pi over WiFi.
The Pi scrapes claude.ai, gets a response, parses executable code, runs it, and sends the
result back to your PC to play through your surround sound.

---

## Recommended OS & Software

| Device | OS | Browser |
|--------|-----|---------|
| Raspberry Pi 4B | Raspberry Pi OS Lite 64-bit | Chromium (headless, pre-installed) |
| PC | Windows 11 (Will extend soon) | — |

---

## Part 1 — Raspberry Pi Setup

### 1.1 Flash the OS
1. Download **Raspberry Pi Imager**: https://www.raspberrypi.com/software/
2. Choose **Raspberry Pi OS Lite (64-bit)**
3. In settings, enable SSH and set your WiFi credentials
4. Flash to your 64GB SD card or USB SSD

### 1.2 First Boot — Install Dependencies
SSH into your Pi, then run:

```bash
sudo apt update && sudo apt upgrade -y

# Python deps
sudo apt install -y python3 python3-pip python3-venv

# Chromium + chromedriver (headless browser)
sudo apt install -y chromium-browser chromium-chromedriver

# Playwright alternative (more stable than Selenium)
pip3 install playwright --break-system-packages
playwright install chromium

# Ollama (local AI for light queries)
curl -fsSL https://ollama.com/install.sh | sh
ollama pull mistral

# Audio tools
sudo apt install -y espeak ffmpeg portaudio19-dev
pip3 install pyttsx3 SpeechRecognition pyaudio --break-system-packages

# mDNS so PC can find Pi as "pi.local"
sudo apt install -y avahi-daemon
sudo systemctl enable avahi-daemon

# Flask for local API
pip3 install flask --break-system-packages

# Selenium (browser automation)
pip3 install selenium --break-system-packages
```

---

## Part 2 — Pi Scraper Script

This script:
- Logs into claude.ai once and saves cookies
- Prepends the [b]/[e] instruction to every prompt
- Sends the prompt, waits for response
- Parses [b] (execute) and [e] (example) tags
- Returns the result

Save as `/home/pi/claude_scraper.py`:

```python
import time
import re
import subprocess
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.chrome.options import Options
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
import pickle
import os

COOKIES_FILE = "/home/pi/claude_cookies.pkl"
CLAUDE_URL = "https://claude.ai"

SYSTEM_PREFIX = (
    "IMPORTANT INSTRUCTION: For any code you output that should be executed, "
    "wrap it in [b] and [/b] tags. For any code that is just an example and "
    "should NOT be executed, wrap it in [e] and [/e] tags. "
    "Always follow this convention. Now here is the actual prompt:\n\n"
)

def get_driver():
    opts = Options()
    opts.add_argument("--headless")
    opts.add_argument("--no-sandbox")
    opts.add_argument("--disable-dev-shm-usage")
    opts.add_argument("--disable-gpu")
    opts.binary_location = "/usr/bin/chromium-browser"
    driver = webdriver.Chrome(options=opts)
    return driver

def save_cookies(driver):
    with open(COOKIES_FILE, "wb") as f:
        pickle.dump(driver.get_cookies(), f)

def load_cookies(driver):
    if not os.path.exists(COOKIES_FILE):
        return False
    driver.get(CLAUDE_URL)
    with open(COOKIES_FILE, "rb") as f:
        cookies = pickle.load(f)
    for cookie in cookies:
        try:
            driver.add_cookie(cookie)
        except Exception:
            pass
    driver.refresh()
    return True

def login_manually(driver):
    print("Opening Claude for manual login...")
    driver.get(CLAUDE_URL)
    print("Please log in manually in the browser window.")
    print("Press Enter here once you're logged in.")
    input()
    save_cookies(driver)
    print("Cookies saved.")

def send_prompt(driver, user_prompt):
    full_prompt = SYSTEM_PREFIX + user_prompt
    driver.get(CLAUDE_URL)
    time.sleep(2)

    wait = WebDriverWait(driver, 20)

    # Find the text input box
    textbox = wait.until(
        EC.presence_of_element_located((By.CSS_SELECTOR, '[contenteditable="true"]'))
    )
    textbox.click()
    textbox.send_keys(full_prompt)
    time.sleep(1)

    # Submit
    textbox.send_keys('\n')

    # Wait for response to finish streaming
    time.sleep(3)
    prev_text = ""
    stable_count = 0
    while stable_count < 3:
        time.sleep(2)
        messages = driver.find_elements(By.CSS_SELECTOR, '[data-testid="assistant-message"]')
        if not messages:
            messages = driver.find_elements(By.CSS_SELECTOR, '.font-claude-message')
        if messages:
            current_text = messages[-1].text
            if current_text == prev_text:
                stable_count += 1
            else:
                stable_count = 0
                prev_text = current_text
        else:
            stable_count += 1

    return prev_text

def parse_and_execute(response_text):
    # Extract executable blocks
    exec_blocks = re.findall(r'\[b\](.*?)\[/b\]', response_text, re.DOTALL)
    example_blocks = re.findall(r'\[e\](.*?)\[/e\]', response_text, re.DOTALL)

    results = []
    for block in exec_blocks:
        block = block.strip()
        print(f"\n[EXECUTING]:\n{block}\n")
        try:
            result = subprocess.run(
                ['bash', '-c', block],
                capture_output=True, text=True, timeout=30
            )
            output = result.stdout + result.stderr
            results.append(f"[Result]: {output.strip()}")
        except subprocess.TimeoutExpired:
            results.append("[Result]: Execution timed out")
        except Exception as e:
            results.append(f"[Result]: Error - {str(e)}")

    # Clean response for TTS (strip tags)
    clean = re.sub(r'\[b\].*?\[/b\]', '[code executed]', response_text, flags=re.DOTALL)
    clean = re.sub(r'\[e\].*?\[/e\]', '[example code]', clean, flags=re.DOTALL)

    return clean, results

def speak(text):
    subprocess.run(['espeak', text])

def main():
    driver = get_driver()

    # Try loading saved cookies
    if not load_cookies(driver):
        # Need to log in manually (only once)
        opts = Options()
        opts.add_argument("--no-sandbox")
        driver.quit()
        driver = webdriver.Chrome(options=Options())
        login_manually(driver)
        driver.quit()
        driver = get_driver()
        load_cookies(driver)

    print("Pi scraper ready. Waiting for prompts from PC...")

    # Run Flask server to receive prompts from PC
    from flask import Flask, request, jsonify
    app = Flask(__name__)

    @app.route('/prompt', methods=['POST'])
    def handle_prompt():
        data = request.json
        user_prompt = data.get('prompt', '')
        print(f"Received prompt: {user_prompt}")

        response = send_prompt(driver, user_prompt)
        clean_response, exec_results = parse_and_execute(response)

        speak(clean_response)

        return jsonify({
            'response': clean_response,
            'executed': exec_results
        })

    app.run(host='0.0.0.0', port=5000)

if __name__ == '__main__':
    main()
```

---

## Part 3 — PC Client Script (Windows 11)

Install Python on your PC first: https://python.org

Then install deps:
```bash
pip install SpeechRecognition pyaudio requests pvporcupine
```

Save as `claude_client.py` on your PC:

```python
import speech_recognition as sr
import requests
import subprocess
import sys

PI_URL = "http://pi.local:5000/prompt"
WAKE_WORD = "hey claude"

def listen_for_wake_word(recognizer, mic):
    print("Listening for 'hey Claude'...")
    with mic as source:
        recognizer.adjust_for_ambient_noise(source)
        while True:
            try:
                audio = recognizer.listen(source, timeout=5, phrase_time_limit=3)
                text = recognizer.recognize_google(audio).lower()
                if WAKE_WORD in text:
                    print("Wake word detected!")
                    return True
            except sr.WaitTimeoutError:
                pass
            except sr.UnknownValueError:
                pass
            except Exception as e:
                print(f"Error: {e}")

def listen_for_prompt(recognizer, mic):
    print("Listening for your prompt...")
    with mic as source:
        audio = recognizer.listen(source, timeout=10, phrase_time_limit=15)
        text = recognizer.recognize_google(audio)
        print(f"You said: {text}")
        return text

def send_to_pi(prompt):
    try:
        response = requests.post(PI_URL, json={'prompt': prompt}, timeout=60)
        data = response.json()
        print(f"Claude: {data['response']}")
        return data['response']
    except Exception as e:
        print(f"Error contacting Pi: {e}")
        return None

def main():
    recognizer = sr.Recognizer()
    mic = sr.Microphone()

    print("Claude PC Client started. Say 'hey Claude' to begin.")

    while True:
        listen_for_wake_word(recognizer, mic)
        try:
            prompt = listen_for_prompt(recognizer, mic)
            send_to_pi(prompt)
        except Exception as e:
            print(f"Error: {e}")

if __name__ == '__main__':
    main()
```

---

## Part 4 — Auto-Start on Boot

### Pi — run scraper on startup:
```bash
sudo nano /etc/systemd/system/claude-pi.service
```

Paste:
```
[Unit]
Description=Claude Pi Scraper
After=network.target

[Service]
ExecStart=/usr/bin/python3 /home/pi/claude_scraper.py
WorkingDirectory=/home/pi
Restart=always
User=pi

[Install]
WantedBy=multi-user.target
```

Enable:
```bash
sudo systemctl enable claude-pi
sudo systemctl start claude-pi
```

### PC — run client on Windows startup:
1. Press `Win + R`, type `shell:startup`
2. Create a shortcut to `pythonw claude_client.py` in that folder

---

## Part 5 — First Run Checklist

- [ ] Pi is on your WiFi
- [ ] Pi is reachable at `pi.local` from your PC
- [ ] You've run the scraper once manually to log into claude.ai and save cookies
- [ ] Ollama is running (`ollama serve`)
- [ ] PC client is running and listening for wake word
- [ ] Say "hey Claude, what's the weather like?" to test end to end

---

## The [b] / [e] Tag Convention

Every prompt sent to Claude automatically gets this prepended:

> "For executable code use [b]...[/b]. For example code use [e]...[/e]."

So Claude's response looks like:

```
Here's how to list your files:
[b]ls -la /home/pi[/b]

And here's what it would look like on Windows (example only):
[e]dir C:\Users[/e]
```

The Pi scraper:
- Sees `[b]` → runs it in bash → captures output
- Sees `[e]` → skips execution, reads it aloud as "example code"
- Everything else → reads aloud via espeak

