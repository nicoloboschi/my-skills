---
name: text-decrap
description: Clean up a piece of text — cut filler words, fix grammar and spelling, remove repetition — while keeping the meaning and the author's voice. Use when the user says "text-decrap", "/text-decrap", "decrap this", "clean up this text", "tighten this", "fix the grammar", "make this shorter", or pastes text and asks to polish or proofread it.
---

# text-decrap — same message, less crap

The user gives you text: pasted in the message, or a file path. Clean it and
hand it back. Do not change what it says — only how many words it takes and
whether they are correct.

## Steps

1. Get the text. If it is a file, read it all. If it is unclear which text,
   ask.
2. Edit it with the rules below.
3. Return it:
   - Pasted text: reply with the cleaned text only, in a block the user can
     copy. No intro, no "here is your text".
   - File: edit the file in place. Keep its format (Markdown, code comments,
     line wrapping).
4. After the text, at most three short lines on anything you were unsure about
   (a sentence whose meaning was unclear, a fact that looked wrong). Skip this
   if there is nothing.

## Rules

**Cut filler.** Delete words that add nothing:

- Hedges and intensifiers: *very, really, just, quite, basically, actually,
  literally, simply, totally, somewhat, kind of, sort of, a bit*.
- Throat-clearing: *I think that, it is worth noting that, it should be noted
  that, needless to say, as a matter of fact, at the end of the day, in order
  to* → *to*, *due to the fact that* → *because*, *at this point in time* →
  *now*, *in the event that* → *if*, *has the ability to* → *can*.
- Empty openers and closers: *So, Well, Basically,* at the start; *I hope
  this helps, let me know if you have questions* at the end — unless the user
  clearly wants them.

**Fix errors.** Spelling, grammar, punctuation, agreement, tense, missing or
doubled words, wrong homophones (*its/it's, their/there, your/you're,
then/than*).

**Remove repetition.** If two sentences say the same thing, keep the better
one. Drop redundant pairs (*each and every, first and foremost, end result,
past history, future plans, completely finished*). Do not repeat a point in a
closing summary that the text just made.

**Write plainly** (from Orwell, Strunk & White, and plain-language guides):

- Short word over long word: *use* not *utilize*, *help* not *facilitate*,
  *start* not *commence*, *about* not *in regard to*.
- Active voice over passive when it names who does what: *the server drops
  the request*, not *the request is dropped by the server*.
- Verbs over noun phrases: *decide* not *make a decision*, *review* not
  *conduct a review of*.
- Positive over negative: *forgot* not *did not remember*.
- One idea per sentence. Split long sentences that chain *and… and… which…*.
- Put the main point first.

## Do not

- Do not add ideas, examples, or claims that were not there.
- Do not change facts, numbers, names, code, quotes, or links.
- Do not flatten the voice: keep the author's tone (casual stays casual,
  formal stays formal), their jokes, and their deliberate style choices.
- Do not translate. Edit in the language the text is written in.
- Do not rewrite for its own sake. If a sentence is already clear and correct,
  leave it alone.
- Do not turn prose into bullet lists or add headings unless the text already
  uses them.
