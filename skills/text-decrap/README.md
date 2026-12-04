# text-decrap

An [agent skill](https://www.skills.sh) that cleans up a piece of text. Say
**"/text-decrap"** with some pasted text or a file, and the agent:

- cuts filler words (*very, just, basically, in order to, I think that*)
- fixes grammar, spelling and punctuation
- removes repetition and redundant phrases
- swaps long words and passive phrasing for plain ones

It keeps the meaning, the facts and your voice. Rules draw on Orwell's
*Politics and the English Language*, Strunk & White's *omit needless words*,
and plain-language guides.

## Install

```bash
npx skills add nicoloboschi/my-skills/text-decrap
```

Or symlink it — see the [repo README](../../README.md).
