# Per-app writing

A chat message, a work email and a terminal command need different writing. Syllune knows which app you are dictating into and uses the right defaults for it.

## The defaults

| Kind of app | Examples | What Syllune does |
|---|---|---|
| **Chat** | Discord, Slack, Teams, WhatsApp, Messenger | Clean, Casual. Short messages keep a relaxed style, no full stop after a single sentence |
| **Email** | Outlook, Gmail, Thunderbird | Polished, Professional. Full sentences and paragraphs |
| **Documents** | Word, Google Docs, Notion, OneNote | Polished, Your own |
| **AI tools** | ChatGPT, Claude, Gemini, Copilot, Cursor | Clean, Your own. Offers **Use as prompt** after you dictate |
| **Code** | VS Code, Visual Studio, JetBrains editors | Exact. Symbols and names you say are written as code |
| **Terminals** | Windows Terminal, PowerShell, Command Prompt | Exact. Never adds a full stop or capital letter that would break a command |
| **Everything else** | | Your default from Settings → Writing |

<!-- S8: check every row against S3's final app_rules defaults and S7's settings page. -->

Setup asks what you will use Syllune for and turns these on for those kinds of app.

## Changing them

Settings → Writing lists the kinds of app with their level and tone. Change any of them, or add a specific app with its own setting.

## Language per app

If you speak more than one language, Syllune remembers which language you use in each app, for example Swedish in a family chat and English in your work email, and leans towards it.

## Use as prompt

In AI tools, the pill offers **Use as prompt** after you dictate. It turns what you said into a clear, structured prompt: what you want, the context, your limits. It keeps everything you said and never adds facts. Take it, or ignore it and keep your plain text.

<!-- S8: drop this section if open question 2 keeps "Use as prompt" out of 1.0. -->

## Fitting into your text

When you dictate into the middle of a sentence, Syllune matches the text around it: no capital letter mid-sentence, no doubled spaces, no stray full stop. If you continue a list, the new item follows the list's style.
