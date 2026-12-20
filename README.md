# LexWeave Lookup for Obsidian

Reading English in Obsidian and stuck on a word? Double-click it in reading view
or in a PDF (while editing, double-click it and click the small icon beside it),
and a card tells you what it means in that sentence, in your own language, with
its pronunciation (IPA) and a button to hear it.

- **A word you don't know**: the meaning that fits the sentence you are reading,
  not just the first one in the dictionary.
- **A phrase or a whole passage**: a translation sentence by sentence, the
  phrases worth knowing in it, and answers to your questions about any part of
  it (grammar, usage, culture, or your own question).
- **A PDF opened in Obsidian**: the same, in Obsidian's own PDF viewer. You can
  also hold Control and point at a word.
- **Something worth keeping**: save it to a review note in your vault, or insert
  the meaning right after the word in your note.

## What you need

- **An API key from one AI company: OpenAI, Anthropic (Claude) or Google
  (Gemini).** You choose the company in the plugin's settings, create the key
  on that company's own site, and paste it in. You pay that company directly
  for what you use, from credit you buy from it first (at least $5).
- Optional: a Google Cloud key for Cloud Translation, and one for Google's cloud
  voices. Without them your AI company translates, and your device's own voices
  read aloud.

## Your key

- **Give your key a spending limit.** Set it at the AI company: we strongly
  suggest $5 (the key's help in the plugin's settings says how). Then, whatever
  happens to the key, you are never charged more than that.
- **Install only plugins you trust.** Obsidian lets every plugin read what it
  keeps on your computer, keys included: that is how its plugins work, and no
  plugin can protect your key from another one.

## Before you install: what this plugin does and doesn't do

Obsidian asks plugins to state these plainly.

- **Source code: not public.** The plugin's source code is kept in a private
  repository. Obsidian's community directory reviews it there and checks that
  every release here is built from it. This repository holds only the release
  files.
- **Payment: the plugin is free; you pay the AI company for what you use.**
  Lookups go to the company you choose, with your own key, and are paid from
  credit you buy from that company. Any charge is between you and that
  company. LexWeave receives nothing from it.
- **Account: an account at the AI company you choose is needed** to create its
  key. There is no LexWeave account.
- **Network use: only the AI company you choose and, if you add their keys,
  Google's translation and voices; and only for what you ask.**
  - **The AI company you choose**, one of the **OpenAI API**
    (`api.openai.com`), the **Claude API** (`api.anthropic.com`) or the
    **Gemini API** (`generativelanguage.googleapis.com`): the text you look up,
    the sentence before and after it (a setting lets you send only the sentence,
    or the whole paragraph), and any question you ask about it. This is how the
    meaning, translation or answer is made. Only the company you chose gets
    it.
  - **Cloud Translation API** (`translation.googleapis.com`), only if you add
    its key: a passage to translate when your AI company is unavailable.
  - **Cloud Text-to-Speech API** (`texttospeech.googleapis.com`), only if you
    choose Google's voices and add its key: the text to read aloud, and a request
    for the list of voices.

  Everything goes straight from Obsidian on your device to these companies.
  There is no LexWeave server in between.
- **Files outside your vault: none.** The plugin writes only inside your vault
  (its settings file, and the notes you choose to save to or insert into), and
  your keys to Obsidian's keychain.
- **Your API keys stay on your device.** They are kept in Obsidian's keychain
  (Settings → Keychain), not in your vault, so syncing or sharing the vault
  doesn't carry them; on another device, paste them there once. Removing this
  plugin leaves them in the keychain: delete them there.
- **No ads, no analytics, no telemetry.** The lookup history and caches stay in
  Obsidian's storage on your device and are never sent anywhere.

Privacy policy: https://lexweave.org/legal/lookup-privacy (see "The Obsidian
plugin").

## Licence

Free to install and use; all rights reserved. See [LICENSE](LICENSE). A few
helper functions from esbuild, the bundling tool, come with their own notice in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

LexWeave Lookup is an independent project. It is not made or endorsed by
Obsidian.
