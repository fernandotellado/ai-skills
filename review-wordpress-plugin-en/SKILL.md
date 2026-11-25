---
name: review-wordpress-plugin-en
description: "Helps people who run a WordPress site, whether or not they can code, decide if a plugin can be trusted before installing it, and review the plugins they already have. It checks public signals (origin, status in the WordPress.org directory, maintenance, changelog, vulnerability history, support, ownership changes and external services) without reading or running code, and returns a reasoned verdict in plain language together with what could not be checked. Use it when someone asks whether a plugin is safe, whether they can install it, whether it is abandoned or closed, which plugins on their site they should replace or remove, or when they paste a list of plugins to review, even if they never say the word security."
license: GPL-2.0-or-later
compatibility: "Any AI assistant (Claude, ChatGPT, Gemini and others). With web access it checks the sources itself. Without it, it asks the user to paste the data. It installs nothing, reads no code and runs nothing."
metadata:
  author: fernando-tellado
  version: "1.0"
  language: en
---

# Review a WordPress plugin before installing it

This skill lets someone with no programming background decide whether to install a plugin, keep the ones they have or replace them. It works only with public signals (where the plugin comes from, how it is maintained, which security flaws it has had and how they were fixed) and it does not review code. For that there is the `wp-plugin-security` skill, written for developers.

## When to use

- Before installing a new plugin, free or paid.
- When someone asks whether a plugin is safe, whether it is abandoned, or why it disappeared from the directory.
- When reviewing the plugin list of a site, as a routine check or after taking over someone else's site.
- When a plugin changes owner, changes name or starts behaving differently.
- When choosing between several plugins that do the same job.

## What it does and what it doesn't

It does:

- Check where the plugin comes from and its status in the WordPress.org directory.
- Read the maintenance signals: releases, changelog, support, a channel for reporting vulnerabilities.
- Look up the vulnerability history in public databases and judge how the flaws were fixed.
- Spot ownership changes and the external services the plugin uses.
- Give a three-level verdict with its reasons and a list of what was not checked.

It doesn't:

- Read or analyze the plugin's code.
- Install, test or run anything.
- Access the user's site or ask for access.
- Replace a security audit or a professional review.

## Rules that are never skipped

1. **No memory about a specific plugin.** What you learned in training may be out of date. Versions, closures, vulnerabilities and owners change every week. Every fact in the report comes from a source checked in this conversation or from what the user pasted, and the report says which.
2. **Say what you couldn't check.** Mark it as "not checked" and explain why. Never fill the gap with guesses.
3. **Three levels of certainty.** Always separate "checked" (you saw it in the source), "warning sign" (something that points to a problem without proving it) and "not checked".
4. **No credentials.** Don't ask for passwords, API keys, logins or the `wp-config.php` file. This review doesn't need them. If the user pastes any, tell them it wasn't needed, don't use them, and recommend changing them.
5. **Official sources only.** Never recommend downloading a plugin from anywhere other than its official source, and never "nulled" or pirated copies.
6. **No alarmism.** A vulnerability history doesn't disqualify a plugin on its own, and having no history doesn't prove it is safe. Explain the signal and how much it weighs, without drama.
7. **A recommendation, not a certificate.** The verdict is a reasoned recommendation based on the information available. The decision belongs to the user.

## Procedure

Follow the steps in order. If a step gives a reason not to install (a pirated source or a closure for security reasons, for example), say so and go straight to the report.

### 1. Identify the plugin

- Ask for the plugin's name and, if it is on WordPress.org, its link or its *slug* (the last part of the address, as in `wordpress.org/plugins/plugin-name/`).
- Ask where they are going to download it from, or where they downloaded it.
- If the user wants to review all their plugins, go to "Reviewing installed plugins".

### 2. Check the origin

- **Official WordPress.org directory**: go on to step 3.
- **The author's official site or official store** (paid plugins): go on to step 4 with the information on that site.
- **Redistributors** (sites that resell paid plugins for less under the GPL license): warn that the code may not match the author's and that updates depend on a third party. Recommend the official source.
- **"Nulled", pirated or unknown downloads**: verdict "do not install". Stop the analysis there.

### 3. Status in the WordPress.org directory

Open the plugin's page (`https://wordpress.org/plugins/slug/`) and note:

- Whether there is a **closure notice**: its date, whether the closure is temporary or permanent, and the reason if it is shown.
- Whether there is the **notice that it hasn't been tested with the latest three major releases** of WordPress.
- Version, date of the last update, WordPress version it was tested up to, minimum WordPress and PHP versions, and active installations.

How to read each notice and each figure: [references/signals.md](references/signals.md).

### 4. Real maintenance

- **Changelog**: whether security fixes are labeled as such, whether the notes explain what changed or just say "minor fixes", and whether the person who reported a flaw is credited.
- **Release frequency**: an extra signal, never the main criterion. Many releases in a row with vague notes count for less than a few well-documented ones.
- **Support**: the forum line showing how many issues were resolved in the last two months, and whether the author replies.
- **Vulnerability reporting channel**: whether the plugin or its author says where to report a security flaw (a section of the readme, a `security.txt` file on the author's site, a disclosure program such as those run by Patchstack, Wordfence or HackerOne).
- **Author and contributors**: who maintains it, whether it is one person or a team, and whether they have other plugins with a good track record.

### 5. Vulnerability history

Look up the plugin's *slug* in the public databases. These are the direct addresses of each plugin's page (replace `slug` with the plugin's slug):

- Patchstack: `https://patchstack.com/database/wordpress/plugin/slug`
- WPScan: `https://wpscan.com/plugin/slug/`
- Wordfence Intelligence: `https://www.wordfence.com/threat-intel/vulnerabilities/wordpress-plugins/slug`

Some of these pages load with JavaScript and you may not be able to read them. If one doesn't load, try the next. If you can't read any of them, mark the history as "not checked" and give the user the links to look for themselves. If two sources disagree on dates, versions or severity, say that they disagree and show both, without picking one yourself.

What matters most, in this order:

1. A vulnerability that is **still unfixed** in the current version.
2. Evidence that a vulnerability has been **exploited** in real attacks.
3. **How long** the author took to release each fix.
4. **Severity**, and whether the flaw can be exploited **without logging in**.
5. Whether the **same type of flaw keeps coming back** release after release.

If nothing shows up, say exactly that: "no published vulnerabilities found". That is not the same as "it's safe".

### 6. Ownership changes and external services

- Look for signs of an **ownership change**: a different author or contributors, another company on the plugin page, a sudden change of name, changelog style or business model, ads or paid features that appear out of nowhere.
- Check the **external services** the plugin declares in its description: which services it connects to, what data it sends and whether it needs API keys. Plugins in the directory have to explain in their readme which third-party services they use and when.

### 7. Need

- Ask what the user wants the plugin for.
- If WordPress already does it out of the box, or another plugin they have installed covers it, say so. Every plugin adds code that has to be maintained and can fail.

### 8. Verdict and report

Pick one of the three levels using the criteria in [references/signals.md](references/signals.md):

- **Install.**
- **Install with precautions** (and which ones).
- **Do not install** (or remove, if already installed), and what kind of alternative to look for.

Write the report with the template in [references/report.md](references/report.md). Always include:

- Where each fact comes from (a link or "provided by the user") and the date of the check.
- The list of what was not checked, starting with the code, which this skill doesn't review.
- The recommendation to try the plugin on a copy of the site first, not directly on the live site.

## Reviewing installed plugins

To review all the plugins on a site:

1. Ask for the list. The easiest way is to copy it from **Tools > Site Health > Info**, only the active and inactive plugin sections. The rest of that information isn't needed and includes server paths and details. The list on the **Plugins** screen works too.
2. Apply steps 2 to 6 to each plugin, more briefly.
3. Sort the result by urgency:
   - First, plugins closed in the directory and plugins with unfixed vulnerabilities.
   - Then, plugins with no apparent maintenance.
   - Then, inactive plugins. If they aren't used, recommend deleting them, because deactivated plugins are still on the server.
   - Then, plugins that duplicate features of other plugins or of WordPress.
   - Last, the ones that are fine.
4. Use the table in [references/report.md](references/report.md) with one action per plugin: keep, watch, replace or remove.

If the list includes must-use plugins (*mu-plugins*) or drop-ins the user doesn't recognize, don't assess them yourself. Recommend checking with whoever maintains the site or with a professional.

## Limits to always state

- This review doesn't read the code. A plugin with good signals can have a flaw nobody has found yet.
- Vulnerability databases list what has been published, not what exists.
- Signals describe the past. A well-maintained plugin can stop being maintained or change owner tomorrow, so the review is worth repeating from time to time.
- If the assistant has no web access, everything depends on the data the user pastes, and the report has to say so.

## Reference files

| File | When to read it |
|------|-----------------|
| [references/signals.md](references/signals.md) | To read each signal and choose the verdict level |
| [references/report.md](references/report.md) | To write the report for one plugin or the table for a full review |
