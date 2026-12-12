# Hands-Free Voice · Build specification

[Start here](README.md) for the experience. Build one conversation that works away from the screen. The devices, libraries and numbers here are reference choices. Preserve who controls the pause, what can be sent and when the microphone reopens.

## 1. Start with one real turn

Use the chat you have. Otherwise make a small client with a transcript, editable composer, **Hands-free**, **Speaker**, **Stop** and an audio panel. Show the actual input device, filter state and whether you're listening, checking or speaking. Don't show “Listening” until capture is ready. Keep these indicators in a fixed space so the composer doesn't jump.

| Job | Working reference | Portable starting point |
| --- | --- | --- |
| Microphone and playback | Swift/AVFoundation helper on an Intel Mac; Web Audio in the VS Code chat | Native audio or an AudioWorklet in a secure browser context. Capture on the device with the mic, not an SSH server. |
| Transcription (ASR) | [faster-whisper](https://github.com/SYSTRAN/faster-whisper), Whisper `large-v3`, CUDA FP16, English, beam 5 | One completed clip per request. A smaller or quantized model is fine; measure missed words on your own mic. |
| Speaker check | [Silero VAD](https://github.com/snakers4/silero-vad) → [WeSpeaker](https://github.com/wenet-e2e/wespeaker) ResNet34 via [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) on CPU | One saved reference vector. No training or diarization service. |
| Speech synthesis (TTS) | [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M), `af_heart`, GPU preferred, CPU also works | Return mono 24 kHz WAV. Play it on the client through one volume control. |

An RTX 3090 Ti ran the heavy models in the reference build. It isn't a requirement. Pin the chosen libraries and model revisions. For a split setup, use an authenticated private connection; send completed clips, not a continuous room feed. Don't log recordings, rejected text or voice vectors. Make clear where accepted text goes, including any hosted language model.

## 2. Let the microphone own the pause

One click enables listening and spoken replies for **this chat**. Open the ASR connection and silently prime TTS then, not after the first question. Discard warm-up audio. Never start capture just because the app loaded.

Resample the actual input rate (even an 8 kHz Bluetooth route) to signed little-endian mono PCM16 at 16 kHz. For an inexpensive local endpoint detector:

1. Divide samples by 32768. For each 20 ms frame (320 samples) compute mean squared amplitude `p`. Start `floor = 0.000025`. Count a frame as active if `p > max(0.00012, 5 * floor)`. Before speech, on quiet frames only, update `floor += 0.08 * (p - floor)`.
2. Start a counter at zero. Add one for active frames, subtract one for quiet frames, never below zero. At eight, start the clip **420 ms before the trigger** using a ring buffer. This preserves the opening syllable. Track the last active sample.
3. End after **2 seconds** without activity (adjustable 0.75–5 s). Keep just 250 ms of trailing quiet. Use audio sample counts, not network or inference time. A minute of idle input can roll over silently; it must not turn listening off.
4. Bound one utterance at 120 s. A verified turn cut off by that limit is an exceptional manual draft, never an automatic send. Tell the user audibly if the conversation needs their attention. Don't count idle time against speech.

Energy detects activity, including a dropped spoon. It does not establish speech or identity. Run the next stage **after** the pause. Transcription may segment internally; join its final segments in order for one decision.

## 3. Build the Bouncer in preview first

Enroll explicitly using a few quiet sentences on the intended mic. Keep only speech spans from Silero (reference: 200 ms minimum silence, no padding), concatenate in order and require at least two seconds of speech. Use the same preprocessing for tests. Extract a 256-float vector with the [English VoxCeleb ResNet34 ONNX model](https://github.com/k2-fsa/sherpa-onnx/releases/download/speaker-recongition-models/wespeaker_en_voxceleb_resnet34.onnx). Save the vector privately with its model version. Offer **Replace** and **Forget**. Treat the vector as sensitive; never commit it. Re-enroll when changing embedding models.

Give two independent consumers the same immutable recording. Only ASR returns words. The verifier returns a decision, never replacement text.

```text
verify(clip, reference):
    speech = concatenate_speech_spans(clip)
    if duration(speech) == 0:    return IGNORE
    if duration(speech) < 0.60:  return UNSURE
    s = cosine(reference, embed(speech))     # dot(a,b) / (norm(a) * norm(b))
    if not finite(s):           raise VerificationError
    if s <= 0.20:               return IGNORE
    if s >= 0.45:               return MATCH
    return UNSURE
```

Those are provisional **cosine similarities**, not probabilities. In preview, show the candidate transcript, detected speech duration, score, decision and elapsed times together. Preview cannot submit. Test quiet speech, a short “yes”, kitchen noise, another speaker, a video alone and yourself over the video. Count false sends **and** missed turns. Adjust the bands against those examples before enabling automatic submission. Don't blacklist phrases like “Thank you.” Sometimes you actually said it.

## 4. Make each result unambiguous

For each clip, bind a fresh capture ID to the current session, chat and composer revision. Run `transcribe(clip)` and `verify(clip, profile)` concurrently. Give both deadlines. When they finish, check ownership again before touching the composer or playing anything. Discard stale results. Consume each ID at most once.

| Result | What happens next |
| --- | --- |
| Empty transcript or `IGNORE` | Drop it. Resume quietly. |
| Nonempty `UNSURE` | Drop it **before** touching chat. Play “Could you say that again?” at most once per 20 seconds. Resume even if the prompt is suppressed or fails. Never combine it with the next attempt. |
| `MATCH` and complete words | Use the same submission path as typing: send if idle, steer the current job if running. Don't execute slash commands, overwrite a typed draft or answer approval cards. |
| Verification missing, invalid or timed out | Stop filtered listening. Say “I couldn't verify your voice. Hands-free is off.” Never silently switch to unfiltered input. |
| Other capture or service failure | Stop and give a short spoken warning plus the specific reason in the UI. If submission is unconfirmed, don't replay it. |

Bundle the short recovery lines as local audio so they work when the synthesis server is down. Give playback a timeout. A missing profile should lead to enrollment, not an unchecked send. Keep manual push-to-talk available as an explicit alternative.

## 5. Give the agent a voice

Expose one tool, `speak({text})`. The agent supplies the words; the application owns the destination, voice and playback. Suggested agent instruction:

> When voice is on, speak the part I need to hear now. Ask ordinary questions naturally. Put details, links and code in chat. Don't read the transcript or narrate each tool call. If a decision requires a click, say what's waiting and leave it for me to review.

- Accept one short plain-text reply at a time (reference: 600 characters, 60 s of audio maximum). Never build a backlog. Return `started`, `busy`, `not_enabled`, `interrupted` or a specific failure. “Started” doesn't mean heard. A spoken reply creates no new user turn.
- Keep listening while the agent reasons and runs tools. Pause capture for **actual playback**, including recovery clips. Cancel any pending capture that could submit over playback. Reopen 350 ms after audio ends if the same session still owns the mic. This is half-duplex audio; use a manual mic press to interrupt the speaker.
- Another app gaining focus isn't a stop request. Stop on explicit off, mute, chat switch, loss of the owning view or a changed mic route. Invalidate late audio and transcripts. Don't resume on a different microphone without a new opt-in.

## 6. The kitchen test

Deliver setup, start/stop and profile deletion instructions. Use a disposable chat and the actual headset. Report what passed, what was simulated and what remains untested.

1. Ask a question, pause for a second mid-sentence, then finish. Expect one complete turn. Add a correction during a slow job. Confirm one steer, no duplicate job.
2. Walk away for over a minute. Speak again. Let a full reply play. Confirm the agent never answers its own speaker. Measure cold and warm **last word → send** and **speech request → audible start** separately.
3. Force two uncertain decisions in a row, then a match. Expect one prompt, no draft and one clean submission. Disconnect the verifier: expect a warning, no send and no unfiltered fallback. Switch chats during inference: nothing should land in the new chat.

**If voices overlap:** a match says the user sounds present, not that every word belongs to them. Continuous TV can also prevent a quiet endpoint. We tried SepFormer plus speaker selection and [WeSep](https://github.com/wenet-e2e/wesep) BSRNN + ECAPA target-speaker extraction. WeSep recovered words over a video that raw ASR missed, but rolling extraction made conversational pauses harder to trust. If you need it, compare both transcripts on the **same take** before changing the live loop. Voice similarity is never authentication.
