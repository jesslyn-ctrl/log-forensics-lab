# 🔥 Taming the Log Firehose: Drain → Triage → Telegram

Hands-on lab for **DevFest Cloud Jakarta 2026**.

StagePass, a concert-ticketing app, breaks in the middle of a flash sale. You're on call. In one Colab notebook you turn tens of thousands of log lines into **one alert an on-call engineer can act on**: what broke, who got hurt, and how much it cost.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jesslyn-ctrl/log-forensics-lab/blob/main/triage_lab_STUDENT.ipynb)

## Start here
1. Open the lab: **https://colab.research.google.com/github/jesslyn-ctrl/log-forensics-lab/blob/main/triage_lab_STUDENT.ipynb**
2. **File → Save a copy in Drive.** Work in that copy ("Copy of triage_lab_STUDENT"): it's yours, and your answers are saved.
3. Run the cells top to bottom with **Shift + Enter**. If Colab warns that the notebook wasn't authored by Google, click **Run anyway**.

No cloning and nothing to install: everything runs in your browser.

## Before you start (2 minutes)
1. A **Google account** (a personal Gmail works best; some work accounts block Colab).
2. Optional: a free **Gemini API key** from [aistudio.google.com/apikey](https://aistudio.google.com/apikey). In Colab, click the 🔑 **Secrets** icon, add `GEMINI_API_KEY`, and turn **Notebook access** on. Without a key, step 5 uses a code-only summary.
3. Optional: **Telegram** on your phone, to receive the incident alert from your own bot (setup below).

Nothing to install, and no Google Cloud project needed.

## How it works
Open the notebook, then run the cells top to bottom with **Shift + Enter**.

| Step | What you do | Tool |
|---|---|---|
| 0 · Setup | Pick the data: `synthetic` (a recorded incident) or `live` (the one the presenter causes on stage) | |
| 1 · Firehose | See why raw logs are too much for grep or an LLM | Python |
| 2a · Drain3 step by step | 🎯 Write a masking regex, the similarity rule and the merge into a template; see how lines are routed and matched | Python |
| 2b · Drain3 on every line | 🎯 Run Drain3 on all lines with your masking rules | Drain3 |
| 3 · Signal | 🎯 Find the templates that are new since things were healthy | pandas |
| 4 · Triage + blast radius | 🎯 Find the trigger and the fans who paid without getting a ticket | pandas |
| 5 · Explain | Gemini explains the root cause from a small evidence pack | Gemini |
| 6 · Alert | Severity decided by code, the alert written for Telegram | Python |

The six 🎯 TODOs are one line each: four show the code to type, two are challenges with only a hint. Each one tells you ✅ correct or ❌ not quite. Stuck? Leave the `...` and the notebook uses the answer so you can keep going. Finished early? Try the two optional 🏆 challenges.

**The rule of the lab:** code finds and counts, Gemini only explains.

## Optional: get the alert on your own Telegram (~5 min)
Without this, step 6 shows the alert as a preview. To get it on your phone from your own bot:

1. **Create a bot:** in Telegram, open **@BotFather** → send `/newbot` → pick a name and a username ending in `bot` → copy the **token** it gives you.
2. **Say hi to your bot:** open your new bot (BotFather sends you the link) and press **Start**. A bot can't message you until you've written to it first.
3. **Add the token in Colab:** 🔑 **Secrets** → **+ Add new secret** → name `TELEGRAM_BOT_TOKEN`, value = the token, **Notebook access ON**.
4. **Find your chat ID:** add a new code cell, run `telegram_chats()`, and copy the number it prints (a positive number for a private chat).
5. **Add it as a secret:** name `TELEGRAM_CHAT_ID`, value = that number, **Notebook access ON**.
6. **Re-run cell 6 · Alert.** The 🚨 alert and the refund CSV arrive in your chat.

**Prefer a group?** Create a Telegram group, add your bot to it, send `/start@your_bot_username` in the group, then run `telegram_chats()` again. Use the group's number (it starts with `-`, keep the minus sign) as `TELEGRAM_CHAT_ID`.

Keep your bot token private: it's only stored in your Colab Secrets, never in the notebook.

## Files
| File | What |
|---|---|
| `triage_lab_STUDENT.ipynb` | The lab notebook |
| `incident.log.gz` | The recorded incident (synthetic data from a fictional app; no real users or payments) |
