⚠️⚠️⚠️⚠️⚠️THIS CODE IS AI GENERATED AND COMES WITH ABSOLUTELY NO WARRANTY⚠️⚠️⚠️⚠️⚠️

# Proofreader

A writing checker for **Microsoft Word 2024 on Windows** and **Firefox**. It underlines spelling,
grammar and style problems as you write, and suggests fixes.

Your text is checked on your own computer. It is not sent to an online service.

*This software was generated with AI and comes with no warranty.*

## What it does

- Checks spelling, grammar, punctuation, sentence structure, clichés and jargon
- Explains its rules, and lets you turn them off
- Offers a thesaurus, a personal dictionary and writing reports
- Supports American and British English, with fiction and non-fiction writing modes

## How it works

1. The add-in reads the text you are writing.
2. Built-in checks look at it, including a spelling dictionary.
3. A copy of LanguageTool running on your computer checks the grammar.
4. Problems are underlined and listed in a side panel.

The Word and Firefox versions share the checks and the panel. Each runs its own LanguageTool.

```mermaid
flowchart TB
  subgraph Word["Microsoft Word"]
    WP["Panel and underlines<br/>(Office.js)"]
  end
  subgraph Firefox
    FX["Underlines and floating panel<br/>(content script)"]
    BG["Background script"]
    FX <--> BG
  end

  CORE["Shared checks<br/>rules, nspell, dictionaries, WordNet"]
  WP --> CORE
  BG --> CORE

  WS["Local server<br/>(Node.js)"]
  FH["Helper program<br/>(Node.js, native messaging)"]
  WP <--> WS
  BG <--> FH

  LT1["LanguageTool<br/>(Java)"]
  LT2["LanguageTool<br/>(Java)"]
  WS -- starts --> LT1
  FH -- starts --> LT2
  CORE -- grammar --> LT1
  CORE -- grammar --> LT2
```

## Built with

| Component | Used for |
|---|---|
| [LanguageTool](https://languagetool.org) | Grammar checking, on your computer |
| Java runtime | Runs LanguageTool |
| [Node.js](https://nodejs.org) | The local server (Word) and helper (Firefox) |
| [Office.js](https://learn.microsoft.com/office/dev/add-ins/) | Working inside Word |
| Firefox WebExtensions | Working inside Firefox |
| [nspell](https://github.com/wooorm/nspell) | Spell checking |
| dictionary-en, dictionary-en-gb | American and British word lists |
| [WordNet](https://wordnet.princeton.edu) (wordnet-db) | The thesaurus |
| office-addin-dev-certs | The certificate for Word's local server |

Made with TypeScript, esbuild, Biome, Inno Setup (installers) and web-ext (Mozilla signing).

## When it uses the internet

- Checking for and downloading updates, from GitHub
- Showing the changelog
- Opening a rule's explanation on the web, only when you click it
- Word only: loading Microsoft's Office.js library

## Updates

```mermaid
flowchart LR
  R["GitHub release"] -- "Settings, then Updates" --> W["Word add-in"]
  R -- "automatic" --> F["Firefox add-on"]
```

Java, Node.js and LanguageTool change only with a new installer.

## Download

**[Latest release](https://github.com/JoesphK/proofreader-releases/releases/latest)** ·
[All releases](https://github.com/JoesphK/proofreader-releases/releases)

| File in a release | What it is |
|---|---|
| `proofreader-update.zip` | Update for an installed Word add-in |
| the `.xpi` file | The Firefox add-on |
| `firefox-updates.json` | Used by Firefox to find new versions |

The installers are not part of the releases. A first-time setup needs an installer,
because it provides LanguageTool, Java and Node.js. The `.xpi` alone cannot check text.

## How to install

### Word, first time
1. Close Word.
2. Run `ProofreaderSetup.exe` and follow the steps.
3. Open Word.

### Firefox, first time
1. Run `ProofreaderFirefoxSetup.exe` and follow the steps.
2. On the last screen, leave **Add Proofreader to Firefox** ticked, if it is shown.
3. Accept when Firefox asks to add it.

If Firefox did not add it, download `proofreader.xpi` from the
[latest release](https://github.com/JoesphK/proofreader-releases/releases/latest),
drag it onto a Firefox window and accept.

### Updating
- **Word:** open Proofreader, then Settings, then **Check for updates**.
- **Firefox:** updates by itself.

You do not need the "Source code" files on a release page to install or update.

### If you have lost an installer
The installers are not on the releases page. Build them from the project folder
(needs Inno Setup 6, a Java JDK and LanguageTool):

- Word: `npm run installer`
- Firefox: first save `proofreader.xpi` from the latest release into `build/firefox/`,
  then run `npm run firefox:installer`

The `.exe` files appear in the `build` folder.

## Licences

Proofreader includes or uses these projects. Each remains under its own licence.

| Project | Licence |
|---|---|
| [LanguageTool](https://github.com/languagetool-org/languagetool) | LGPL 2.1 or later. Its own libraries have further licences, listed in its `third-party-licenses` folder |
| [Eclipse Temurin](https://adoptium.net) (Java runtime) | GPL 2.0 with the Classpath Exception |
| [Node.js](https://github.com/nodejs/node/blob/main/LICENSE) | MIT, with further licences for bundled parts |
| [nspell](https://github.com/wooorm/nspell) | MIT |
| [dictionary-en, dictionary-en-gb](https://github.com/wooorm/dictionaries) | MIT and BSD |
| [WordNet 3.0](https://wordnet.princeton.edu/license-and-commercial-use) | WordNet licence |
| [wordnet-db](https://github.com/moos/wordnet-db) | MIT |
| [office-addin-dev-certs](https://github.com/OfficeDev/Office-Addin-Scripts) | MIT |

Office.js is loaded from Microsoft and is covered by Microsoft's terms.

WordNet 3.0 Copyright 2006 by Princeton University. All rights reserved.
