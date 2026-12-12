# Hands-Free Voice · Tech Seed

**Talk to your agent while you make dinner. Leave the keyboard in the other room.**

v0.1 · 2026-12-12 · by [Matt Taylor](https://github.com/matthewjosephtaylor) · [MIT](../LICENSE)

[Build specification](BUILD.md) · [All Tech Seeds](../README.md)

Put on a headset, turn on **Hands-free** once and ask your agent to compare two recipes. While it's working, add “Actually, there are six of us.” It takes the correction without starting a second job. You hear “The lentil soup is quicker. I've put the quantities for six in chat.” You don't hear a table of ingredients, Markdown syntax or a running commentary on tool calls.

That last part matters. **Give the agent a `speak(text)` tool.** Let it write something worth hearing and leave the detailed answer where you can read it later.

## How it works

```text
Headset → two-second pause → one recording
  ├─ Whisper: what was said? ────┐
  └─ WeSpeaker: whose voice? ────┤
                                 ↓
     Ignore or ask for a repeat ← Bouncer
                                  ↓ match
                            Send or steer
                                  ↓
Headset ← Kokoro ← speak(text) ← Agent
```

The microphone decides **when you're done**. Whisper large-v3 transcribes the recording while WeSpeaker compares it to a voice sample you enrolled. Neither gets to cut your sentence short because a word was hard to recognize.

We call the speaker check the **Bouncer**. A match can go to chat. A clear nonmatch or silence goes nowhere, even if the transcriber invented “Thank you.” If it's unsure, you hear “Could you say that again?” and the mic comes back on. No mystery draft waiting for a click.

Start with a headset. The Bouncer can reject a recording of somebody else. It can't pick your words out of two people talking at once, tell whether you're addressing the agent, or authorize a purchase.

## Plant this

Give this directory to a coding AI:

> Read README.md and BUILD.md. Add this voice loop to my existing chat, or build a small local chat if needed. Start with a real headset and a preview that cannot send. Show me how to enroll, test and forget my voice. Then connect accepted speech to the same send and steer actions as typing. Give the agent explicit speech output. Deliver a working conversation, setup instructions and evidence from the kitchen test. No Memex installation required.

**Your choices:** the microphone, language, chat or model endpoint, and which machines may process audio. Start on one machine. Get permission before using paid services, sending audio elsewhere or exposing a server. Accepted text follows your chat's normal data policy.

**Provenance:** Developed in Memex with a MacBook, VS Code Remote SSH and a GPU Linux host. The [build spec](BUILD.md) is portable. The similarity thresholds are starting values, not accuracy claims. A fresh build from this packet has not yet been verified.
