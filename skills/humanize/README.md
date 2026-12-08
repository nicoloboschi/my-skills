# humanize

An [agent skill](https://www.skills.sh) that cleans up a piece of text and
makes technical writing sound like the person who did the work. Say
**"/humanize"** with some pasted text or a file, and the agent:

- cuts filler words (*very, just, basically, in order to, I think that*)
- fixes grammar, spelling and punctuation
- removes repetition and redundant phrases
- swaps long words and passive phrasing for plain ones
- in articles, strips AI patterns (slogans, punchlines, "not X but Y", hype
  words) and brings back the real process, surprises and limits, without
  inventing any
- drops decorative formatting: bold on every takeaway, bullet lists for
  connected ideas, callouts, emojis, separators between every section

For an article it returns the revised text, then a separate list of
structural changes, possible factual inconsistencies, and questions only the
author can answer.

It keeps the meaning, the facts and your voice. Rules draw on Orwell's
*Politics and the English Language*, Strunk & White's *omit needless words*,
and plain-language guides.

## Install

```bash
npx skills add nicoloboschi/my-skills/humanize
```

Or symlink it — see the [repo README](../../README.md).
