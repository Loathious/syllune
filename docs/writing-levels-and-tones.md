# Writing levels and tones

Speech is not writing. People say "um", start a sentence twice and correct themselves halfway. Syllune can tidy that up, and the edit level decides how much.

## Edit levels

| Level | What it does | What it never does |
|---|---|---|
| **Exact** | Writes your words as you said them, with punctuation and capital letters | Remove or change a word |
| **Clean** | Removes fillers ("um", "you know"), stutters and false starts. Applies your corrections: "at three, actually four" becomes "at four". Turns spoken lists into lists | Rephrase what you said |
| **Polished** | Everything Clean does, and also smooths grammar and joins choppy sentences, so it reads as written text | Add facts, change names, numbers or links, or answer what you dictated |

Every level keeps your names, numbers, dates, links and code exactly. If an edit would lose one of them, Syllune writes the less edited version instead.

Polished uses the built-in AI. If smart writing is off, Polished works like Clean.

The limits are checked after every edit: Clean may change at most about one word in seven, Polished about a third. An edit over its limit is not used; you get the less edited version, and the pill says so.

## Tones

The tone decides how the text sounds. It only applies at Clean and Polished.

| Tone | Sounds like |
|---|---|
| **Your own** | You. Your choice of words and your style are kept |
| **Casual** | Relaxed, like a message to a friend |
| **Professional** | Clear and polite, like a work email |

## Choosing a level and tone

- Set the default in Writing → Levels and tones.
- Each kind of app can have its own level and tone, for example Professional in email and Exact in a terminal. See [Per-app writing](per-app-writing.md).

## See what changed

After a dictation the pill shows what was edited. From there you can:

- **Undo** the edit and get exactly what you said.
- **Redo** the dictation at another level, without speaking again.

## Smart writing (the built-in AI)

Polished and some of Clean's harder cases use a small AI model that runs on your PC. It downloads when you turn on smart writing, in setup or later in Settings → Smart writing. Nothing is sent anywhere, and there is nothing else to install.

Smart writing also fixes words the speech model was unsure of, using the sentence around them, and leaves words it was sure of alone.

Without it, Exact and Clean still work.
