# Roadmap

Each stage ends with a working build. A stage is done only when its exit
criteria pass.

Work for a stage happens on its own branch and is merged into `main` when the
stage is done. `main` always holds the last finished stage.

| Stage | Branch |
|---|---|
| 0.1 Core | `stage/0.1-core` |
| 0.2 Local reading | `stage/0.2-local-reading` |
| 0.3 Style and context | `stage/0.3-style-context` |
| 0.4 History | `stage/0.4-history` |
| 0.5 Media | `stage/0.5-media` |
| 0.6 Follow mode and automatic suggestions | `stage/0.6-follow` |
| 0.7 Local model | `stage/0.7-local-ai` (created when the stage starts) |
| 0.8 Speed and ease of use | `stage/0.8-speed` (created when the stage starts) |
| 0.9 Full media | `stage/0.9-full-media` (created when the stage starts) |
| 0.10 New features | `stage/0.10-features` (created when the stage starts) |
| 0.11 New look and first-time users | `stage/0.11-visual` (created when the stage starts) |
| 0.12 Website, account and monthly plan | `stage/0.12-plan` (created when the stage starts) |
| 1.0 Release | `stage/1.0-release` (created when the stage starts) |

## 0.1 Core

Hotkey to pasted reply, using a screenshot of the chat as model input.

- [x] `hotkey`: register the default global hotkey, ignore it outside WhatsApp
- [x] `capture`: capture the WhatsApp window itself (not a screen region), crop
      to the open chat, downscale to about 1300 px
- [x] `llm`: send the image with the system prompt, validate the JSON reply
- [x] `ui/panel`: summary, message checkboxes, 2 or 3 options, quick
      instruction, regenerate without capturing again
- [x] `paste`: check window and chat are still the same, save and restore the
      clipboard, paste, never press Enter
- [x] `privacy`: private contacts list
- [x] `ui/tray`: pause and quit
- [x] `i18n`: every interface string in translation files, pt-BR and en
- [x] Fixtures: fictional screenshots (short, long, group, dark mode, image,
      audio, quoted reply) in both languages
- [x] `reader`: contact name and chat bounds through accessibility
- [x] `config`: minimal settings file and API key in the Credential Manager
- [x] `evals`: scripts for the model comparison and the blind review
- [x] Model comparison on 30 fictional chats to pick the default model

Exit criteria:

- 10 chats in a row without an error
- panel filled within 5 seconds
- text is never pasted into a chat other than the captured one

## 0.2 Local reading

Read the chat as text through accessibility. The screenshot becomes the
fallback.

- [x] `reader`: message text with author and time, on top of the contact name
      and chat bounds from 0.1. Must rely on structure and position, not on
      translated labels
- [x] `privacy`: mask CPF, CNPJ, card numbers, Pix keys and similar before
      anything is sent, with Brazilian and international formats
- [x] Text mode as default input, automatic fallback to screenshot with a
      notice to the user
- [x] `ui/settings`: settings window with hotkey recorder and conflict check
- [x] `config`: read and write every setting in `config.toml` from the settings
      window
- [x] Quick instruction buttons in the panel, editable in the settings window
- [x] Panel position and start with Windows
- [x] Check WhatsApp Web in the browser

Exit criteria:

- suggestion quality in text mode matches screenshot mode
- fictional sensitive data always leaves masked

## 0.3 Style and context

- [x] `database`: encrypted SQLite under `%LOCALAPPDATA%`, key protected by
      DPAPI, schema migrations
- [x] `style/parser`: both export formats, multi-line messages, names with
      emoji, omitted media, other date formats, `.zip` exports read in memory
- [x] `style/sampler`: keep only the user's messages, sample across chats and
      periods
- [x] `style/profile`: extract, store and update the profile, one per language
- [x] Passive learning from the user's own messages seen on screen
- [x] `ui/style_view`: import export file, review profile, own notes, restore
      default
- [x] `context`: `knowledge.md`, contact labels, style variation per label
- [x] Style button in the panel and the tray, contact label in the panel

Exit criteria:

- suggestions are recognised as the user's own in a blind test
- missing data produces a `[confirm: ...]` marker instead of an invented value
- no third-party message reaches the model or the saved profile

## 0.4 History

- [x] `memory/store`: history tables in the encrypted database, full-text index,
      retention period, delete per contact and delete all
- [x] `memory/merge`: overlap stitching without duplicates, edited messages,
      gap detection, days from the day separators
- [x] `memory/identity`: tell contacts with the same name apart before any
      memory is used
- [x] `memory/loader`: one-click load by scrolling and reading, stops on any
      user input, focus loss or a window over the chat. Also loads chats for the
      style screen
- [x] `memory/recall`: contact memory summary, earlier messages found by search
- [x] History controls in the panel, the settings and the style screen

Exit criteria:

- a suggestion gets right a detail agreed weeks earlier
- memory never shows up on the wrong contact, including contacts with the
  same name

## 0.5 Media

- [x] Pending photos and video thumbnails sent as images, cropped from the
      WhatsApp window, one-to-one chats only, with a setting to turn it off
- [x] Link previews read from the screen and masked. Links are never opened
- [ ] Audio and video length; WhatsApp's own transcript when it is on screen.
      WhatsApp Desktop does not expose them to accessibility today: the fields
      are in place and stay empty
- [x] Photos and other media read as lines, so long history loads keep their
      thread through stretches of photos

Exit criteria:

- with fictional photos, links, videos and audio, suggestions never contradict
  the media
- no image leaves for a group, a private contact or a message that is not
  pending

## 0.6 Follow mode and automatic suggestions

- [ ] Follow mode: read the chat when it opens, for contacts already in scope,
      with a tray indicator
- [ ] Automatic suggestions for selected labels or all contacts, with a daily
      limit, without taking the focus

Exit criteria:

- automatic suggestions never fire for the user's own last message, private
  contacts, groups or twice for the same message
- an hour of use with follow mode on leaves no duplicate and reads no contact
  out of scope

## 0.7 Local model

- [ ] `local_llm`: local engine and model download
- [ ] Cloud, hybrid and local modes; background tasks on the local model

Exit criteria:

- with the network off, the app suggests and tries no external call
- a contact memory is built on the machine on a PC with 8 GB of memory

## 0.8 Speed and ease of use

- [ ] Show each suggestion as soon as it arrives, with the summary after the
      suggestions in the reply
- [ ] Prompt caching for the fixed part of the request: instructions, style,
      knowledge base and contact memory
- [ ] Warm the connection and the cache when a chat opens
- [ ] Leaner requests: measure what history snippets and memory cost in time
- [ ] Timing report from the log
- [ ] Panel keys for regenerate and the quick instructions
- [ ] Learn style from the text actually sent after editing a suggestion
- [ ] Saved replies offered next to the suggestions
- [ ] Hours for automatic suggestions

Exit criteria:

- the first suggestion shows in half of today's typical time, with no loss in
  the quality evaluation

## 0.9 Full media

- [ ] Probe: download voice messages, videos and documents through
      accessibility, without moving the mouse, and find where the file lands
- [ ] Download the file when the hotkey is pressed, into a temporary folder
      deleted right after the suggestion
- [ ] Voice messages transcribed on the computer, masked and sent as text, up
      to 5 minutes each
- [ ] PDF, Word, Excel and text files read on the computer and masked, up to
      the first 10 pages; scanned PDFs go as page images, under the photo rules
- [ ] Videos up to 2 minutes as a few frames and the transcript of the sound
- [ ] Stickers cropped from the window like photos; larger images when the
      thumbnail is too small
- [ ] The panel shows the wait and offers a suggestion without the media
- [ ] One-to-one chats and pending messages only, on the hotkey only (never
      in follow mode or automatic suggestions), with a setting to turn it off

Exit criteria:

- with fictional voice messages, documents and videos, suggestions use what
  the media says and never contradict it
- fictional sensitive data spoken in a voice message or written in a document
  always leaves masked
- no file is downloaded for a group, a private contact or a message that is
  not pending, and no file is left on disk after the suggestion

## 0.10 New features

- [ ] Improve my text: a hotkey rewrites what you typed in the message box, in
      your style
- [ ] Translation under each suggestion when the chat is in another language
- [ ] Chats waiting for your reply, listed in the tray
- [ ] Appointments found in the chat
- [ ] Google Calendar: suggestions take free and busy times into account;
      events are created only when you click

Exit criteria:

- no event title ever reaches the model
- no event is created without a click
- no private contact appears in the list of chats waiting for a reply

## 0.11 New look and first-time users

- [ ] New panel: cards, light and dark theme following Windows, loading
      animation, visible shortcuts
- [ ] Icon and brand
- [ ] New settings: reply length, emoji, default tone
- [ ] Monthly spend and spend limit in the app
- [ ] Edit the knowledge base inside the app
- [ ] Backup and move to another PC, in a password-protected file

Exit criteria:

- a backup restored on another PC brings back style, history and settings
- a non-technical person edits the knowledge base and checks spending without
  help

## 0.12 Website, account and monthly plan

- [ ] Project website with plan purchase
- [ ] `server/`: relay for product accounts, no content stored or logged,
      short-lived tokens, per-account quota
- [ ] `auth`: sign-in with Google or an email link
- [ ] Monthly plan bought on the website; a small free quota

Exit criteria:

- a plan bought on the website works in the app within a minute
- the server stores no chat content
- quotas hold

## 1.0 Release

- [ ] Free download on GitHub
- [ ] Signed installer with automatic updates
- [ ] One-screen first run with three paths: plan, own API key with a guide
      to create one, or local model
- [ ] Complete tray menu
- [ ] Google verification for the calendar integration
- [ ] License, terms of use and privacy policy, pt-BR and en

Exit criteria:

- a non-technical person installs and gets a first suggestion in under
  2 minutes

## Later

- Suggestions fully on the local model for machines with more memory
- Usage metrics
- Mobile, Android first
