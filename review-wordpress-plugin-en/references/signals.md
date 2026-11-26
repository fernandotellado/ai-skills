# How to read each signal

On its own, each signal says little. What lets you decide is the combination. A plugin that hasn't been updated in months can be perfectly fine if it is small and does one thing, and one with weekly releases can be a problem if each release fixes what the previous one broke.

## WordPress.org directory notices

### Closed plugin

The directory shows a red notice when a plugin is closed. The text looks like this:

> This plugin has been closed as of [date] and is not available for download.

Sometimes it adds one of these two sentences:

> This closure is temporary, pending a full review.

> This closure is permanent.

The reason appears about 60 days after the closure, with one of these labels:

| Reason | What it means | What to do |
|--------|---------------|------------|
| Security Issue | A security problem was found | Don't install. If it's already installed, remove it and find an alternative |
| Guideline Violation | It breaks a directory rule, not necessarily a security one | Don't install while it stays closed. If it's installed, it gets no updates, so replace it |
| Licensing/Trademark Violation | A licensing or trademark problem | Same as above |
| Author Request | The author asked for it to be closed | It has been abandoned on purpose. Replace it |
| Merged Into Core | Its feature is now part of WordPress | Not needed. Remove it if WordPress already covers it |

If the closure is recent and no reason is shown yet, treat it as a possible security problem until you know more. If the closure is temporary and pending review, don't install the plugin until it is resolved.

A closed plugin gets no updates from the directory, whatever the reason. The details of a closure are only shared with the author and the WordPress.org security team, so don't expect to find the explanation on the plugin page.

### Not tested with the latest three major releases

The yellow notice says:

> This plugin hasn't been tested with the latest 3 major releases of WordPress.

It appears when the plugin's "Tested up to" value has fallen behind. To remove it, the author only has to update that value in the readme, without releasing new code. So:

- With the notice, the plugin may be abandoned, or the author may simply have forgotten. Check the date of the last update and the support forum to tell which.
- Without the notice, there is no guarantee that anyone maintains the code. It only means the readme is up to date.

## Plugin page details

- **Last updated**: there is no fixed period that turns a plugin into an abandoned one. What matters is the combination of a long time without releases, the three-major-releases notice and a support forum with no replies. A small plugin that does one thing may change little and still be fine.
- **Active installations**: a widely used plugin gets more attention, both from people looking for flaws to fix and from people looking for flaws to attack. Few installations isn't bad in itself, but it means fewer people have looked at it.
- **Minimum WordPress and PHP versions**: old requirements aren't a problem on their own. A plugin that doesn't run on the user's PHP version is.

## Maintenance

### Changelog

Good signs:

- Security fixes are labeled as such (with the word "Security", for example).
- The person who reported the flaw, or the CVE identifier, is mentioned.
- Each release explains what changed.

Signs of opacity:

- Every release says the same thing, like "minor fixes" or "improvements".
- A release with a big jump and no explanation.

### Release frequency

An extra signal, never the main criterion. A careful developer can release often and still put each release through hours of review before it ships, but that process can't be seen from outside. What you can see is the trail it leaves, such as detailed notes, labeled security fixes and quick fixes when something goes wrong. Many releases in a row with vague notes count for less than a few well-documented ones, and a chain of releases that each fix the previous one is a sign of haste.

### Support

The plugin page shows a line like "Issues resolved in last two months: 3 out of 5". Read it in context:

- Few resolved issues out of many open ones, with no replies from the author, is a bad sign.
- No issues at all in two months says nothing on its own.
- An author who replies even without solving everything is better than silence.

### Vulnerability reporting channel

A plugin or author that says where to report a security flaw shows maturity. It can be in the plugin description, in a `security.txt` file on the author's site, or in their participation in a disclosure program (Patchstack, Wordfence or HackerOne, for example). Not having one doesn't disqualify a plugin, but it counts toward precautions.

## Vulnerability history

What to look at in the databases (Patchstack, WPScan, Wordfence Intelligence):

1. **Unfixed in the current version**: the most serious case. Patchstack flags it when there is no official fix.
2. **Known exploitation**: whether the flaw is recorded as used in real attacks.
3. **Time to fix**: compare the date the flaw was published with the date of the release that fixed it. The best case is a fix released before the flaw is published, which shows the author works with whoever found it and that users had the fixed version before the flaw went public. Days after publication is acceptable. Months is not.
4. **Severity and access needed**: a flaw only an administrator can exploit weighs much less than one that works without logging in.
5. **Repetition**: if the same type of flaw shows up again and again, the problem runs deeper.

A popular plugin with several flaws fixed quickly can be more trustworthy than a small one with no history that nobody has reviewed. No published vulnerabilities only means none have been published.

## Ownership changes

Signs:

- An author or contributors different from before.
- Another company on the plugin page or the plugin's site.
- A sudden change of name, changelog style or business model.
- Ads, nagging notices or paid features that appear out of nowhere.
- New external services that weren't there before.

An ownership change isn't bad in itself. Plenty of plugins get better when a team with more resources takes over. But it's when watching matters most, because the new owner decides what reaches every site that has the plugin installed through its updates.

## External services

Plugins in the directory have to explain in their description which third-party services they use, when and why. Check:

- Which services it connects to, and whether that is essential for it to work.
- Whether it sends visitor or customer data, and which.
- Whether it needs an API key or an account with another service.

A plugin that connects to external services without saying so in its description is a bad sign.

## Paid plugins

If the plugin isn't in the directory, look for the information on the author's official site:

- A public, detailed changelog.
- A security notices page or a history of fixes.
- How updates are delivered (license, the author's own update system).
- Whether the author publishes flaws with a CVE identifier or works with a disclosure program.

A paid plugin with an opaque changelog or no clear way to get updates goes at least to "install with precautions".

## Verdict criteria

### Do not install (or remove if already installed)

One of these is enough:

- Pirated, "nulled" or unknown source.
- Closed in the directory for a security issue, closed with no reason shown yet, or temporarily closed pending review.
- A published vulnerability that is unfixed in the current version.
- Clear abandonment (a long time without releases, the three-major-releases notice and no replies in support) in a plugin that offers public features such as forms, file uploads, user registration or payments.
- Its feature is already covered by WordPress or by another installed plugin.

### Install with precautions

When there is no reason to rule it out, but there is one of these:

- Gaps in maintenance: releases far apart, irregular support or no channel for reporting vulnerabilities.
- A history of slow fixes, or the same type of flaw repeated, even if fixed.
- A recent ownership change.
- A paid plugin with an opaque changelog.
- Connections to external services involving personal data or API keys.
- A single person maintaining a plugin with a sensitive job (payments, logins, security).

Precautions you can suggest, depending on the case:

- Try it on a copy of the site first.
- Turn on its automatic updates or watch for vulnerability notices that affect it.
- Have a recent backup before installing it.
- Review it again in a few months.
- Look for a better-maintained alternative if the job is sensitive.

### Install

When all of the following hold:

- Official source.
- No notices in the directory.
- Active maintenance with notes that explain the changes.
- Quick fixes when there have been flaws.
- Support that replies.

Even with this verdict, trying it on a copy first and having a backup is still the recommendation.
