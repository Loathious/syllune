# Languages

## Which languages work

Syllune lists a language only when one of its speech models meets the same quality bar for it: few wrong words, names spelled right, and text within about a second and a half of when you stop talking on a PC it is suggested for. So every language you can pick works well.

Arabic, Bulgarian, Catalan, Chinese, Croatian, Czech, Danish, Dutch, English, Filipino, Finnish, French, German, Greek, Hungarian, Indonesian, Italian, Japanese, Korean, Malay, Norwegian, Polish, Portuguese, Romanian, Russian, Slovak, Spanish, Swedish, Thai, Turkish, Ukrainian and Vietnamese.

<!-- S8: confirm against the final model list (S2). Provisional list from the S1 test run of 2026-11-29. -->

Swedish uses a model trained on Swedish speech, so Swedish dictation is about as accurate as English.

New languages join when a model meets the bar for them. If a listed language does not work well for you, please [send a language quality report](https://github.com/syllune-app/syllune/issues/new?template=language_quality.yml).

## Choosing your languages

Setup asks which languages you speak. Change them later in Settings → Languages.

Syllune detects the language of each dictation, but only among the languages you chose. It never jumps to a language you do not speak because a word sounded like it.

If you pick one language, detection is skipped and every dictation is in that language.

## Switching languages while you talk

Most people speak one language per dictation, and that is the default.

If you often switch in the middle, for example a Swedish sentence and then an English one, turn on **I switch languages while I talk** in setup or in Settings → Languages. Syllune then splits the recording at your pauses and picks the language for each part, so nothing you said is dropped.

- It needs at least two chosen languages.
- It is a little slower than normal dictation.
- A single word from another language inside a sentence is usually kept as you said it, but works best when it is a name or a common word.
- When it is off, it costs nothing: none of it runs.

## Speech models

Setup suggests a speech model for your PC and your languages. Settings → Speech model shows the others, what each is best at and how fast it is on your PC, with the suggestion marked. A model that does not cover all your languages says so.

Every model on the list meets the quality bar for the languages it is offered for. There is no "fast but worse" choice.

## Accents and microphones

Accuracy depends as much on the microphone as on the model. A laptop's built-in microphone in a big room, or a Bluetooth headset in call mode, can make several times as many mistakes as a headset or desk microphone. If Syllune notices that, the pill says so now and then with one tip. See [Troubleshooting](troubleshooting.md#words-come-out-wrong).
