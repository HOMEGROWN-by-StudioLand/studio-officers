# Installing the officers

<!-- The same steps are on HOMEGROWN's guide page, "Check your website with the Website Officers": change both. -->

You need a computer, the Claude app, and a paid Claude plan.

## Set it up once

1. **Download the Claude app** and sign in: https://claude.com/download
2. Press **Code** at the top of the sidebar.
3. Above the box you type in, pick **Local**, then press the folder beside it and **Open folder**. Make a new folder for
   your site (for example `my-studio-site`) and pick that. If your site's code is on your computer, pick its folder
   instead.
4. **Ask Claude to install them.** Copy this and send it:

   ```
   Install the Website Officers for me from https://github.com/HOMEGROWN-by-StudioLand/studio-officers and tell me if you need anything from me.
   ```

5. Say yes when it asks to install them. When it's done, start a new session in the same folder.

## Run one

1. Tell Claude which one you want, and give it your website's address: "words pass on my site" (or "clutter pass",
   "simplicity pass", "delight pass", "consistency pass", "grandma pass", "Godzilla my site").
2. The first time, it asks you a few questions about your site. After that it goes straight to work.
3. When it's done, it opens a quiz. Answer it, press **Copy my answers**, and paste them back to Claude.

Each officer remembers your answers in a hidden `.officers` folder inside your site's folder. Always open the same folder,
so it remembers what you said last time.

**Claude says it can't open your site?** In the app's **Settings**, open **Claude Code** (it may be called **Code**) and
turn on **Let Claude use the built-in browser**. It asks before it opens your site the first time.

**Want the newest versions?** Ask Claude to "update the Website Officers from
https://github.com/HOMEGROWN-by-StudioLand/studio-officers".

## In a normal Claude chat

A normal chat can read the words on your site, but it can't click through it or see it on a phone. The words and clutter
officers work well there. Simplicity, delight, consistency, grandma and Godzilla only do part of their job, so use **Code**
in the app for those.

1. In Claude, open **Settings**, then **Capabilities**, and turn on **Create and edit files** (it may be called
   "Code execution and file creation").
2. Download the zip for each officer you want:
   [words](downloads/words.zip), [clutter](downloads/clutter.zip), [simplicity](downloads/simplicity.zip),
   [delight](downloads/delight.zip), [consistency](downloads/consistency.zip), [grandma](downloads/grandma.zip), [godzilla](downloads/godzilla.zip).
3. Go to https://claude.ai/customize/skills, press **+**, choose **Create skill**, then **Upload a skill**. Upload one
   zip at a time.
4. Start a new chat and say "words pass on my site" (or any of the others above).

A normal chat doesn't remember the last one. At the end of each round the officer gives you a file: keep it, and attach it
the next time you run that officer.

## For Claude, when someone asks you to install these

The person asking probably isn't a developer, so run this yourself and never ask them to open a terminal.

1. Run `claude plugin marketplace add HOMEGROWN-by-StudioLand/studio-officers`, then
   `claude plugin install website@studioland`. To update: `claude plugin marketplace update studioland`, then
   `claude plugin update website@studioland`.
2. If there is no `claude` command, download this repo somewhere temporary and copy every folder in
   `plugins/website/skills/` into `.claude/skills/` in the folder they opened. If a folder with the same name is already
   there and isn't one of these, ask before replacing it.
3. Check that all seven are there: words, clutter, simplicity, delight, consistency, grandma, godzilla.
4. Tell them it's done, and to start a new session in the same folder and say "words pass on my site".
