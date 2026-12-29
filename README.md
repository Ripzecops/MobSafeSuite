# MobSafeSuite

**See what a mobile or web app leaks while it is running.** MobSafeSuite captures traffic with [mitmproxy](https://mitmproxy.org/) and flags sensitive data in the terminal as requests go by.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![macOS](https://img.shields.io/badge/platform-macOS-lightgrey)

## What it flags

| Finding | Where it looks |
|---|---|
| Unencrypted `http://` requests | URL |
| Passwords | Request body |
| API keys | Request body |
| Email addresses | Request body |
| Possible card numbers | Request body |

## How it works

```mermaid
flowchart LR
    A[Phone or browser] --> B[mitmproxy<br/>port 8080]
    B --> C[logs/traffic.json]
    C --> D[Live alerts<br/>in terminal]
```

## Run it

The launcher opens a second Terminal window, so it currently works on macOS only.

```bash
git clone https://github.com/Ripzecops/MobSafeSuite.git
cd MobSafeSuite
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python -m mobproxy.cli
```

Press `1` to start, then send a test request from another terminal:

```bash
curl -x http://localhost:8080 -d "username=test&password=example" http://httpbin.org/post
```

To inspect a phone, set its Wi-Fi proxy to your computer on port 8080 and install the mitmproxy certificate from `http://mitm.it`.

For a browser view of the same log, use [Mobproxy Analyzer Web](https://github.com/Ripzecops/Mobproxy-analyzer-web).

## Handle logs with care

`logs/traffic.json` stores full requests, including headers and passwords, in plain text. Delete it after testing and never commit it. Detection uses pattern matching, so expect some false positives.

Only capture traffic from devices and apps you own or have permission to test.

## Author

Rifnas IM · [GitHub](https://github.com/Ripzecops) · [LinkedIn](https://www.linkedin.com/in/rifnas-mohd-924990352/)
