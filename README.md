# Daily Water Hydration Tracker

### One-Sentence Starting Prompt:
> Create a web-based interactive daily water hydration tracker with visual progress feedback.

---

## Features
- **Visual Feedback**: Fully animated water bottle that fills up as you log your water intake. Shows a wave animation and an overall progress percentage.
- **Goal Setting**: Customize your daily hydration target (from 500 ml to 10,000 ml).
- **Quick Logging**: Quick-add buttons for 150ml, 250ml, 350ml, and 500ml, or enter a custom amount.
- **History & Actions**: Real-time log of today's entries with timestamps, and actions to undo the last entry or reset the entire day.
- **Goal Celebration**: Interactive celebration dialog with confetti/emojis when you reach your target.
- **Persistence**: Automatically saves progress to `localStorage` so data survives page refreshes, and resets automatically on day change.

---

## Kiro Spec
The Kiro-generated spec (messages log and session state) is stored unmodified in the `.kiro/` directory:
- [session.json](file:///.kiro/session.json)
- [messages.jsonl](file:///.kiro/messages.jsonl)

---

## How to Run the App Locally

### Method 1: Open Directly in Browser
Since the application is built entirely as a single-file, zero-dependency HTML/CSS/JS client-side app, you can open it directly:
1. Double-click [index.html](file:///home/ubuntu/projects/kiro-challenge/index.html) or open it using your web browser.

### Method 2: Serve Locally using Python
If you prefer serving it over a local server:
1. Open your terminal in this directory.
2. Run:
   ```bash
   python3 -m http.server 8000
   ```
3. Open `http://localhost:8000` in your web browser.
