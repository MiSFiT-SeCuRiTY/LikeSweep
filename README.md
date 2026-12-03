<p align="center">
  <img src="likesweep.svg" width="128" height="128" alt="LikeSweep Logo">
</p>

# 🧹 LikeSweep

<p align="center">

**Clean up your Instagram likes. One sweep at a time.**

A simple browser extension that helps you bulk remove liked Instagram posts and reels.

</p>

<p align="center">

![Platform](https://img.shields.io/badge/Platform-Chrome%20%7C%20Edge-blue?style=for-the-badge&logo=googlechrome&logoColor=white)
![Manifest](https://img.shields.io/badge/Manifest-V3-green?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-orange?style=for-the-badge)

</p>

---

## ✨ About

**LikeSweep** is a lightweight browser extension designed to make managing your Instagram likes easier.

Instead of manually unliking posts one by one, LikeSweep automates the selection and removal process directly through Instagram's **Your Activity → Likes** page.

### 🚀 Features

- 🧹 **Bulk Unlike** — Remove multiple liked posts in batches.
- ⚙️ **Custom Batch Size** — Choose how many posts to process at a time.
- ⏱️ **Adjustable Delays** — Configure randomized delays between actions.
- 🎯 **Run Limit** — Set a maximum number of likes to remove per session.
- ▶️ **Start, Pause & Resume** — Control the process whenever you want.
- 🛑 **Stop Control** — End an active run.
- 📊 **Live Progress** — Track removed likes and total progress.
- 🔄 **Automatic Refresh** — Refreshes the Instagram page during long runs.
- 🔒 **Privacy Focused** — No external servers, analytics, or tracking.
- 🛡️ **Safety Checks** — Pauses when unexpected page changes, warnings, or verification challenges appear.

---

## 📥 Installation

LikeSweep is currently installed manually using your browser's extension developer mode.

### Step 1 — Download LikeSweep

1. Open this repository on GitHub.
2. Click the green **Code** button.
3. Select **Download ZIP**.
4. Extract the downloaded ZIP file to a folder on your computer.

Alternatively, clone the repository:

```bash
git clone https://github.com/MiSFiT-SeCuRiTY/LikeSweep.git
```

### Step 2 — Open your Extensions page

Choose your browser:

| Browser | Extensions page |
|---|---|
| Google Chrome | `chrome://extensions` |
| Microsoft Edge | `edge://extensions` |

Copy the appropriate address into your browser's address bar and press Enter.

### Step 3 — Enable Developer Mode

1. Find the **Developer mode** toggle.
2. Turn it ON.
3. You should now see additional extension management options.

### Step 4 — Load LikeSweep

1. Click **Load unpacked**.
2. Navigate to the extracted LikeSweep folder.
3. Select the folder containing `manifest.json`.
4. LikeSweep should now appear in your installed extensions.

### Step 5 — Pin the Extension

1. Click the puzzle-piece icon in your browser toolbar.
2. Find **LikeSweep**.
3. Click the pin icon to keep it accessible.

🎉 **Installation complete!**

---

## 📖 How to Use LikeSweep

Follow these steps to remove your Instagram likes.

### 1. Log in to Instagram

Open [Instagram](https://www.instagram.com/) and log in to your account normally.

> LikeSweep does not ask for or handle your Instagram password.

### 2. Open Your Likes page

Navigate to:

[https://www.instagram.com/your_activity/interactions/likes/](https://www.instagram.com/your_activity/interactions/likes/)

You can also open this page using the **Open my Likes page** button in the LikeSweep popup.

### 3. Open LikeSweep

Click the LikeSweep extension icon in your browser toolbar.

You will see the extension popup with its controls, settings, and progress information.

### 4. Configure Your Settings

Before starting, adjust the settings according to your needs.

| Setting | Description |
|---|---|
| **Batch Size** | Number of posts selected before each Unlike action. |
| **Minimum Delay** | Minimum waiting time between actions. |
| **Maximum Delay** | Maximum waiting time between actions. |
| **Max Likes Per Run** | Maximum number of likes to remove in one session. |

💡 **Beginner tip:** Start with a small limit, such as `20`, and observe how the extension behaves before increasing it.

### 5. Start Removing Likes

Click **Start**.

LikeSweep will:

1. Find the liked posts on your Instagram page.
2. Select posts according to your batch size.
3. Wait for the configured randomized delay.
4. Click the Unlike button.
5. Confirm the action when Instagram asks.
6. Verify that the selected posts were removed.
7. Continue until the run limit is reached or no liked posts remain.

You can close the popup while the process is running. The extension continues working in the Instagram tab.

---

## 🎮 Extension Controls

| Control | Function |
|---|---|
| ▶️ **Start** | Starts a new removal session. |
| ⏸️ **Pause** | Safely pauses the current session. |
| ▶️ **Resume** | Continues a paused session. |
| 🛑 **Stop** | Ends the current session. |
| 🌐 **Open my Likes page** | Opens your Instagram Likes page. |

### 📊 Progress Indicators

The extension icon also displays the current status.

| Indicator | Meaning |
|---|---|
| Number | Currently running; shows likes removed in this run. |
| `‖` | Paused. |
| `!` | Paused because attention is required. |
| `✓` | Finished or run limit reached. |

---

## ⚙️ Recommended Settings

If you're new to LikeSweep, these are useful starting settings:

| Setting | Suggested Value |
|---|---:|
| Batch Size | 20 |
| Minimum Delay | 3 seconds |
| Maximum Delay | 8 seconds |
| Max Likes Per Run | 20 |

These are starting suggestions, not guaranteed safe limits.

If you're processing more likes, consider using smaller batches and longer delays. Instagram can still restrict automated activity.

---

## 🛡️ Safety & Important Notes

LikeSweep is designed to pause rather than continue when something unexpected happens.

It pauses when:

- Instagram displays a rate-limit warning.
- Instagram requests account verification or a CAPTCHA.
- An unexpected dialog appears.
- Instagram's page layout changes.
- The extension cannot verify that an action completed successfully.

**Important:**

- LikeSweep never attempts to bypass CAPTCHAs, account verification, or Instagram restrictions.
- Do not run large batches immediately. Start small.
- If Instagram displays a warning, stop and wait before trying again.
- No extension can guarantee that Instagram will not restrict your account.

---

## 🔧 Troubleshooting

| Problem | Solution |
|---|---|
| Extension does not start | Reload the Instagram tab and try again. |
| Likes page not detected | Make sure you are logged in and on the Likes page. |
| Layout may have changed | Make sure Instagram is set to English. |
| Extension pauses unexpectedly | Read the popup message and follow the instructions. |
| Instagram asks for verification | Complete verification yourself. |
| Instagram rate-limits activity | Wait several hours before trying again. |
| Extension stops after an update | Reload the extension and your Instagram tab. |

**Note:** LikeSweep currently supports Instagram's desktop website in English. It works with liked posts and reels displayed on the Likes page. Comment likes and story likes are not supported.

---

## 🔐 Privacy

Your privacy matters.

- No external servers.
- No analytics or tracking.
- No collection of Instagram passwords.
- No external login automation.
- Settings and progress are stored locally in your browser.

### Permissions

| Permission | Purpose |
|---|---|
| `storage` | Saves settings and progress locally. |
| Instagram website access | Allows the extension to interact with your Likes page. |

---

## 🧪 Testing

The project includes an automated test suite that uses a fake Instagram Likes page.

Requirements:

- Node.js 18 or newer
- Google Chrome or Microsoft Edge

Run the tests:

```bash
node test/e2e.mjs
```

The test suite does not access Instagram or modify your account.

---

## 📂 Project Structure

```text
LikeSweep/
│
├── manifest.json
├── background.js
├── content.js
├── shared.js
├── popup.html
├── popup.js
│
└── test/
    ├── mock-likes.html
    └── e2e.mjs
```

---

## ⚖️ Disclaimer

LikeSweep is an independent, unofficial browser extension. It is not affiliated with, endorsed by, sponsored by, or connected to Instagram or Meta Platforms, Inc.

Instagram is a trademark of Meta Platforms, Inc.

Use this extension responsibly and in accordance with Instagram's Terms of Use. You are responsible for activity performed on your account.

---

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

<p align="center">

### 🧹 LikeSweep

**Less clicking. Cleaner likes.**

Made for easier Instagram activity management.

⭐ If you find this project useful, consider giving the repository a star!

</p>
