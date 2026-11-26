# Report templates

Write in plain language, for someone who doesn't code. Explain technical terms the first time they appear. Don't add sections you have no data to fill.

## Report for one plugin

```
## [Plugin name]

**Verdict:** [Install / Install with precautions / Do not install]
**In one sentence:** [the main reason for the verdict]

### What I checked

- Origin: [official directory / author's site / other] ([link])
- Directory status: [no notices / closed (date, reason) / not tested with the latest three major releases]
- Latest version and date: [version, date]
- Maintenance: [what the changelog, support and security channel show]
- Published vulnerabilities: [none published / summary: how many, severity, whether fixed and how long it took]
- Ownership changes: [no signs / signs found]
- External services: [which, what data they receive, whether they need an API key]

Each fact has its source: [link] or "provided by the user". Checked on [date].

### Warning signs to keep an eye on

- [only if there are any, marked as warning signs, not facts]

### What I didn't check

- The plugin's code. This review doesn't read it.
- [any data that couldn't be accessed, and why]

### What I recommend

1. [main action]
2. Try it on a copy of the site first, not on the live site.
3. [specific precautions if the verdict is "with precautions", or an alternative if it is "do not install"]
```

## Reviewing several plugins

Start with a two- or three-sentence summary of what is most urgent. Then the table, sorted by urgency (closed plugins and unfixed vulnerabilities first, the ones that are fine last):

```
| Plugin | Status | Main signal | Action |
|--------|--------|-------------|--------|
| [name] | [active / inactive] | [closed for security / unfixed vulnerability / no apparent maintenance / duplicates X / no issues] | [remove / replace / watch / keep] |
```

Below the table:

- One line for each plugin marked to remove or replace, with the reason and an alternative if there is one.
- The list of what wasn't checked, starting with the code.
- When the review should be repeated.

## Phrases you don't use

- "This plugin is safe." Say which signals are good and what wasn't checked.
- "This plugin is infected" or "malicious", unless an official source says so. In that case, cite the source.
- Any figure about versions, dates or vulnerabilities that doesn't come from a source you checked or from what the user pasted.
