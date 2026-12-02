# Next: one-phone modes (owner's request, 2026-12-02)

Both modes run on **one phone** (only the owner has Mesa). Not built yet.

## 1. Shared earbuds ("one ear each")

The owner wears the right earbud, the other person the left. Each hears the
other in their own language.

**How it would work (reuses what exists):**
- One microphone: the phone's own mic hears both people.
- Two Gemini streams on that mic: one translating into the owner's language,
  one into the other person's. With `echoTargetLanguage=false` each stream
  stays silent for speech already in its language, so the routing happens on
  its own: the owner's speech is voiced only by the other-language stream,
  and vice versa.
- In the browser, each translated track is panned hard left or right
  (Web Audio `StereoPannerNode`).

**Constraints to design around:**
- **Use the phone mic, not the earbud mic.** As soon as a Bluetooth earbud mic
  is used, the link drops to mono "call" audio and left/right is lost
  (research report, Bluetooth section). The setup screen must force the
  phone mic and check stereo with a left/right test sound.
- Both voices on one mic: the same-room filter is not needed (it is one
  speaker track), but the two people talking at once will be harder.
- Names card: both names, entered at the start.

**Test:** left/right test tone; ES↔PL talk at a table; each hears only the
other, in the right ear.

## 2. Listening in a group ("I'm the only one who doesn't understand")

A group talks Spanish or Polish. The owner listens in their own language in
earbuds and with captions, and can answer.

**Listening:** the phone mic picks up the room, one Gemini stream translates
it into the owner's language (earbuds + live captions). Speaker names are
not known: captions show "Someone" unless voices can be told apart later.

**Answering, three ways (owner chooses each time):**
- **Hold to talk:** while held, the room translation pauses and the owner's
  speech goes to a stream that translates it into the group's language,
  played aloud on the phone speaker.
- **Show it:** the same, but shown as large text to turn the screen towards
  the group (no sound).
- **Type it:** type in the owner's language, the phone translates it to text
  and can read it aloud. Needs a text translation call and text-to-speech;
  new server-side endpoints, still with server-only keys and the spending cap.

**Constraints:** the phone speaker playing the answer must not be picked up
and translated back (pause listening while it plays). Which language the
group speaks: auto-detect, or the owner picks ES/PL.

**Test:** a recorded group conversation played near the phone; check delay,
captions, and that answers are not translated back.

## Order and effort (estimate)

Mode 2 "listen only" is the smallest step (one stream, no new routing), then
hold-to-talk, then mode 1 (stereo routing and the phone-mic setup), then
typed answers (new text and speech endpoints).
