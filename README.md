# Raskladka — automatic keyboard layout switcher

**English** · [Русский](README.ru.md)

Typed `ghbdtn` when you meant `привет`? After the space, Raskladka fixes the word, switches the keyboard
layout and plays a click. Like Caramba or Punto Switcher, for Mac and Windows: English ⇄ Russian.
Works offline and sends nothing anywhere. The only request to the internet is the one you make yourself:
**Check for Updates…** in the menu.

This repository only holds the installers.

## What it does

- **Layout.** A word typed in the wrong layout (Russian ⇄ English) is fixed after Space or Enter, and the
  layout switches by itself.
- **Typos.** One obvious typo is fixed: `првет` → `привет`, `ghdtn` → `привет`, `keybaord` → `keyboard`.
- **Context.** Looks at the neighbouring words (`у мня` → `у меня`) and leaves names, code and abbreviations
  alone (`Дурова`, `NativeScript`, `ГОСТ`).
- **Suggestions.** When it is not sure, it asks: the word is marked and up to three variants stand under the line.
  `Tab` takes the first one, `⌥1`–`⌥3` (on Windows `Alt+1`–`Alt+3`) any of them, `Esc` leaves the word alone. Also for a
  right word in the wrong form: `ваши участник` → `участники`. Your answers are remembered on this computer only.
- **Spaces and hyphens.** Words stuck together are split (`приветкак` → `привет как`, `inthe` → `in the`), a space in
  the wrong place is moved (`при вет` → `привет`), a missing hyphen is put back (`както` → `как-то`), a space forgotten after a comma is added
  (`привет,как` → `привет, как`), a space before a comma or a full stop is removed (`привет , как` → `привет, как`).
- **Commas in Russian text.** `хотел прийти но` → `хотел прийти, но`, `знаю что делать` → `знаю, что делать`: before «но», «а», «поэтому»,
  «потому что», «что», «чтобы», «который». Other commas are up to you.
- **Capital letters.** `ПРивет` → `Привет`, `HEllo` → `Hello`, and `пРИВЕТ` with Caps Lock on → `Привет`.
- **Developer vocabulary.** Knows `JSON`, `DevOps`, `kubectl`, `nginx`… and Russian IT slang:
  `задеплоить`, `фича`, `пофиксить`.
- **My words.** The “My words…” menu item takes your own words — names, brands, slang (`Йцут` becomes
  `Qwen`), words to leave alone (the login `ntcn` doesn't become «тест») and replacements (`спс` → `спасибо`).
  The lists can be saved to a file and loaded on another computer, Mac or Windows.
- **Undo.** `Backspace` right after a fix brings back what you typed; if a `?`, `!`, a comma or a full stop comes next, only the space is erased. Undo the same word twice and it is
  remembered. Double `Shift` converts the last word or the selected text by hand.
- Click sound (several to choose from), off in chosen apps, starts at login. Everything is in the menu:
  the keyboard icon in the menu bar (Mac) or next to the clock (Windows). The menu is in English or Russian: as your system, or as you choose.

## Download

Open the [latest release](../../releases/latest) and download the file for your computer:

| Computer | File |
|---|---|
| Mac (Apple Silicon and Intel), macOS 13 or later | `Raskladka-….dmg` |
| Windows 10 (1803 or later) or Windows 11 | `Raskladka-Setup-….exe` |

## Install on Mac

1. Open the `.dmg` and drag **Raskladka** to the Applications folder.
2. Open Raskladka from Applications. If macOS says it cannot verify the app — that's expected, it is not
   from the App Store: **System Settings → Privacy & Security → Open Anyway**.
3. macOS asks for **Accessibility** access — turn on the switch next to Raskladka. Without it the app
   cannot see what you type.

The keyboard icon appears in the menu bar. Raskladka starts by itself when you log in.

## Install on Windows

1. Run `Raskladka-Setup-….exe`. If Windows shows "Windows protected your PC" —
   **More info → Run anyway**.
2. Next → Finish. No administrator rights and no internet needed.

The icon appears at the bottom right, next to the clock (it may be hidden under the ˄ arrow). Raskladka
starts by itself when you sign in to Windows.

## Update

From version 2.0.5 on: menu → **Check for Updates…**. Raskladka asks this page for a newer version only when
you choose this item. If there is one, it downloads it, checks it, replaces itself and starts again. Your words
and settings stay. On the Mac the Accessibility access should stay too; if fixes stop after an update, remove the
old entry in Accessibility with "−" and allow access again.

By hand, or from a version before 2.0.5:

- **Mac:** quit Raskladka (menu → Quit), drag the new version from the `.dmg` to Applications and replace
  the old one. Then in Accessibility remove the old entry with "−" and add the new one with "+".
- **Windows:** just run the new installer — it replaces the old version and keeps your settings and
  learned words.

## Uninstall

- **Mac:** menu → Quit, then drag Raskladka from Applications to the Trash.
- **Windows:** Settings → Apps → Raskladka → Uninstall.

`SHA256SUMS.txt` in every release holds the checksums of the files.

## License

The app is free. The Russian word frequencies come from
[FrequencyWords](https://github.com/hermitdave/FrequencyWords) by Hermit Dave (film and TV subtitles,
OpenSubtitles 2018), CC BY-SA 4.0. Our table made from them is under the same license and is attached to the
release as `word_freq.txt`. Phrase statistics: Tatoeba contributors, CC BY 2.0 FR. Forms of Russian words: [OpenCorpora](https://opencorpora.org/), CC BY-SA 3.0, unchanged files of the [pymorphy3-dicts-ru](https://pypi.org/project/pymorphy3-dicts-ru/) package. The app also includes Hunspell dictionaries from LibreOffice (ru_RU, en_US, en_GB) and the
WeCantSpell.Hunspell library (MPL 1.1 / GPL 2.0 / LGPL 2.1).
