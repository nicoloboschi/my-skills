---
name: humanize
description: Make a piece of text, especially technical writing, sound like the person who did the work — cut filler and AI-sounding patterns (slogans, punchlines, "not X but Y", forced parallelism, hype words), fix grammar, remove repetition — while keeping facts, numbers, scope and the author's voice. Use when the user says "humanize", "/humanize", "text-decrap", "decrap this", "make this sound less AI", "clean up this text", "tighten this", "fix the grammar", "make this shorter", or pastes text or an article and asks to polish, proofread or de-AI it.
---

# humanize — same message, less manufactured

The user gives you text: pasted in the message, or a file path. Clean it and
hand it back. Do not change what it says: facts, numbers, scope and
confidence stay the same. Change how it reads.

## Steps

1. Get the text. If it is a file, read it all. If it is unclear which text,
   ask.
2. Edit it with the rules below. For a short text, the cleanup rules are
   enough. For an article, blog post or report, also follow "Humanize
   technical writing" and its execution procedure.
3. Return it:
   - Pasted text: reply with the cleaned text only, in a block the user can
     copy. No intro, no "here is your text".
   - File: edit the file in place. Keep its format (Markdown, code comments,
     line wrapping).
4. After the text, the notes. Short text: at most three short lines on
   anything you were unsure about. Article: the separate list from "Output"
   below. Skip any part that has nothing in it.

## Cleanup rules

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

---

## Humanize technical writing

### Objective

Transform technical writing into authentic, intellectually engaging prose that sounds like a knowledgeable practitioner sharing their work, rather than an AI generating a polished narrative around a set of facts.

Preserve technical accuracy, depth, authorial intent, and meaningful complexity. Prioritize authenticity over polish, curiosity over persuasion, and substance over rhetorical effectiveness.

Never fabricate experiences, opinions, experimental results, motivations, or personal anecdotes to make writing sound more human.

---

### 1. Narrative and intellectual authenticity

#### 1. Write to share a discovery, not to deliver a message

Let the argument develop through reasoning, observations, and evidence. Avoid making every paragraph serve a predetermined conclusion.

**Avoid:**
> A raw log remembers. A memory system learns.

**Prefer:**
> The raw log had the correction in it, and the agent even reread it, but it still repeated the same mistake.

#### 2. Establish why the author cares

Explain the motivation behind the work when it is known. A reader should understand why the author investigated the subject.

**Avoid:**
> In this article, we explore the effectiveness of different memory architectures.

**Prefer:**
> We weren't sure whether their benchmarks captured how coding agents actually use memory, so we decided to reproduce the approach inside Hermes.

#### 3. Include the process, not just the outcome

Describe how the author arrived at a finding, especially when inspecting results changed their understanding.

**Avoid:**
> The primary bottleneck is model inference rather than search latency.

**Prefer:**
> We expected the raw log to lose time in its searches. It doesn't: a log search takes 30 to 50 ms.

#### 4. Preserve genuine surprises

Unexpected findings give a research article intellectual personality. Do not rewrite them as if the outcome was obvious from the beginning.

**Avoid:**
> The experiment demonstrates that memory costs stabilize over time.

**Prefer:**
> The raw log's cost per ticket did not keep climbing, which surprised us. It flattened out around ticket 400.

#### 5. Show where the author's assumptions were wrong

Keep evidence that contradicts the author's initial expectations. It makes the investigation more interesting and credible.

**Avoid:**
> The results validate our approach across multiple agent categories.

**Prefer:**
> We expected learned memory to matter most for background agents. On Haiku, the biggest accuracy improvement actually came from deep work.

#### 6. Explain why subsequent experiments happened

Present experiments as responses to questions raised by previous results, rather than as an arbitrary sequence of benchmarks.

**Avoid:**
> To further evaluate scalability, we conducted an additional experiment with 1,000 tickets.

**Prefer:**
> The first 500 tickets left us with two questions: whether the raw log's cost would keep climbing, and what would happen if memory had no time to consolidate. So we ran 1,000 tickets back to back.

#### 7. Include concrete observations from the work

Specific details from debugging, traces, experiments, implementation, or real usage are more valuable than generic commentary.

**Avoid:**
> Excessive retrieval can introduce distracting information.

**Prefer:**
> In one of the failed runs, the right memory was recalled alongside 153 others.

#### 8. Preserve unresolved problems

Not every problem needs a solution by the end of the article. State what remains difficult or unknown.

**Avoid:**
> Future improvements will further optimize retrieval quality.

**Prefer:**
> The right memory was usually there. The agent just wasn't picking it out. That's what we're working on now.

#### 9. Let the author's background shape the perspective

Use knowledge and experience that genuinely belong to the author. Do not add generic personal reflections to simulate personality.

**Avoid:**
> As engineers, we are constantly fascinated by the possibilities of artificial intelligence.

**Prefer:**
> Most of our work on agent memory has been about what happens across executions, rather than within a single conversation.

#### 10. Never invent intellectual authenticity

Do not fabricate surprise, uncertainty, failed experiments, personal opinions, or research anecdotes.

If the source does not contain enough information about the author's experience, identify questions the author could answer.

**Ask the author:**
> Was there a result you initially expected to be different? What did you find when you inspected the failed runs?

Do not invent answers.

---

### 2. Sentence construction and rhythm

#### 11. Avoid excessive rhetorical contrasts

LLMs frequently construct arguments using symmetrical opposing statements. Use them sparingly.

**Avoid:**
> Search remembers. Learning understands. One retrieves the past; the other shapes the future.

**Prefer:**
> Searching the log gives the agent access to previous attempts, including the ones that were wrong.

#### 12. Avoid the constant "not X, but Y" pattern

Do not artificially frame ordinary technical distinctions as revelations.

**Avoid:**
> The challenge is not storing information, but knowing what matters.

**Prefer:**
> Storing information is relatively straightforward. Deciding what to retain becomes harder as the history grows.

#### 13. Remove unnecessary punchlines

A paragraph does not need to end with a memorable statement.

**Avoid:**
> Hatchery built one half. We measured the other.

**Prefer:**
> We haven't tested a stronger writing model yet, and that's the next experiment.

#### 14. Avoid short, decorative paragraph introductions

Do not precede concrete information with a polished sentence that merely announces it.

**Avoid:**
> Speed has an up-front price. Building the memory costs $11.

**Prefer:**
> Building the memory from three users' months of chat cost $11.

#### 15. Vary sentence length naturally

Do not force all sentences to be short, punchy, and independently quotable. Allow longer sentences when ideas are connected.

**Avoid:**
> The agent searches. It reads. It refines. It searches again. Each step costs money.

**Prefer:**
> The agent searches, reads the results, refines its query and searches again, invoking the model an average of 6.6 times per question.

#### 16. Use fragments only when they serve a purpose

Sentence fragments can sound conversational, but repeated fragments create an artificial cadence.

**Avoid:**
> Same agent. Same model. Different memory. Dramatically different results.

**Prefer:**
> Both agents ran the same model inside Hermes, with only the memory implementation changed.

#### 17. Avoid artificial parallelism

Do not force multiple sentences, headings, or arguments into identical grammatical structures.

**Avoid:**
> Interactive agents need speed. Deep work agents need depth. Background agents need efficiency.

**Prefer:**
> An interactive assistant has someone waiting for a response. A coding agent can spend much longer investigating a problem, while an autonomous help desk might need to handle thousands of similar tasks cheaply.

#### 18. Do not optimize every sentence for impact

Some sentences simply need to communicate information. Allow ordinary technical prose.

**Avoid:**
> Every search is a debt the agent must repay.

**Prefer:**
> Every search result is added to the model's context.

#### 19. Prefer natural connective prose

Connect related thoughts instead of presenting each observation as a separate rhetorical beat.

**Avoid:**
> More memory helps. Until it doesn't. Context becomes crowded. Accuracy falls.

**Prefer:**
> Increasing the recall budget helped up to a point, but beyond 4,096 tokens we couldn't distinguish the improvement from run-to-run variance.

#### 20. Use contractions naturally

Contractions are appropriate when they match the author's voice. Do not systematically insert or remove them.

**Avoid:**
> It is important to acknowledge that we have not yet evaluated this configuration.

**Prefer:**
> We haven't tested that configuration yet.

#### 21. Do not artificially introduce imperfections

Authenticity does not require grammatical errors, typos, awkward sentences, excessive slang, or deliberately inconsistent punctuation.

Write naturally rather than attempting to imitate superficial signs of human authorship.

#### 22. Use punctuation for meaning, not dramatic effect

Em dashes, colons, semicolons and parentheses are legitimate tools. Avoid using any of them repetitively to manufacture emphasis.

**Avoid:**
> The result was clear — memory works — but only under the right conditions.

**Prefer:**
> Memory improved accuracy under some configurations, although the additional cost was substantial.

---

### 3. Structure and organization

#### 23. Use descriptive headings

Headings should help readers navigate the article rather than demonstrate creativity.

**Avoid:**
> One mistake, two memories

**Prefer:**
> An example from CL Bench

**Avoid:**
> The theory, scored

**Prefer:**
> What we expected, and what we measured

#### 24. Avoid unnecessarily naming ordinary concepts

Do not invent a framework, principle, dilemma, pillar, or taxonomy unless it provides genuine analytical value.

**Avoid:**
> The Four Dilemmas of Agent Memory

**Prefer:**
> Every memory implementation has to decide when to store, when to search, what to retrieve, and how to handle changing facts.

#### 25. Do not impose symmetry on the article

Sections do not need matching lengths, identical structures, or the same number of observations.

Let the complexity and importance of each topic determine how much space it receives.

#### 26. Remove redundant summaries

Avoid stating the same conclusion in the introduction, executive summary, table, results section, discussion, and conclusion.

If a table already communicates a finding, use the surrounding prose to explain something the table cannot.

**Avoid:**
> As the table shows, Hindsight is faster, cheaper, and equally accurate.

**Prefer:**
> Most of the latency difference came from the number of model calls, rather than the time spent searching.

#### 27. Do not summarize every section

Trust the reader to understand the evidence without an explicit takeaway at the end of every subsection.

**Avoid:**
> This clearly demonstrates the importance of learning at write time for scalable background agents.

**Prefer:**
> By the last hundred tickets, the raw log was costing $0.0457 per ticket, compared with $0.0142 for Hindsight.

#### 28. Let the conclusion be proportionate

The conclusion should resolve the main question, communicate an implication, or identify what remains unknown. It should not repeat the entire article.

**Avoid:**
> In conclusion, memory systems provide compelling advantages in accuracy, efficiency, and scalability across a diverse range of agent workloads.

**Prefer:**
> We've only tested one small writing model so far. A stronger one is the next experiment.

#### 29. Avoid forced narrative closure

Do not end by declaring a winner, restating the title, or manufacturing a profound final sentence.

Some articles can end with an open question or an invitation to continue the research.

**Avoid:**
> The future of agent memory belongs to systems that learn.

**Prefer:**
> When their three-tier implementation is available, we'd like to run it through these benchmarks.

#### 30. Allow the evidence to determine the structure

If a surprising example is more informative than aggregate metrics, present it early. If an implementation detail matters to interpreting a benchmark, explain it before the results.

Do not mechanically apply a standard introduction–problem–solution–benefits–conclusion template.

---

### 4. Vocabulary and tone

#### 31. Prefer concrete language over abstract language

Replace generic abstractions with the actual mechanism, behavior, or observation.

**Avoid:**
> The system achieves significant operational efficiency improvements.

**Prefer:**
> The agent makes fewer model calls per ticket.

#### 32. Avoid corporate and promotional vocabulary

Avoid words that make technical findings sound like product marketing unless the context genuinely requires them.

Common examples include: unlock, empower, transformative, revolutionary, groundbreaking, seamless, unparalleled, robust, game-changing, and cutting-edge.

**Avoid:**
> Hindsight unlocks unprecedented efficiency for autonomous agents.

**Prefer:**
> Hindsight processed the 1,000 tickets for $14, compared with $31 for the raw log.

#### 33. Remove empty intensifiers

Let the magnitude of the evidence communicate its importance.

**Avoid:**
> The results reveal a remarkably significant improvement in accuracy.

**Prefer:**
> The score increased from .333 to .515.

#### 34. Avoid generic academic filler

Do not use formal language merely to sound authoritative.

**Avoid:**
> It is worth noting that the aforementioned methodology introduces certain limitations.

**Prefer:**
> There is one limitation to this setup.

#### 35. Avoid generic AI transitions

Remove transitions that announce reasoning without contributing to it.

Examples include:
- It is important to note.
- Interestingly, it turns out that.
- Let's dive deeper.
- This brings us to an important question.
- At its core.
- In today's rapidly evolving landscape.

**Avoid:**
> Interestingly, it turns out that the primary bottleneck lies elsewhere.

**Prefer:**
> The searches themselves took less than half a second in total.

#### 36. Use metaphors only when they improve understanding

A metaphor should clarify a technical relationship, not decorate the prose.

**Avoid:**
> Memory is the compass that guides agents through an ocean of information.

**Prefer:**
> Learned memory acts as a cache over the raw log.

The latter describes an architectural relationship that has concrete implications for cost, latency, and consistency.

#### 37. Avoid artificially elevated vocabulary

Use technical terminology where it improves precision. Otherwise, prefer familiar words.

**Avoid:**
> The agent leverages historical contextual artifacts to facilitate decision-making.

**Prefer:**
> The agent searches previous conversations before deciding what to do.

#### 38. Preserve the author's distinctive expressions

Do not normalize every unusual phrase into generic professional English.

**Keep:**
> The title is also kinder to memory systems than the post is.

This communicates a particular author's perspective more effectively than:

> The title presents a somewhat different perspective from the article's conclusions.

#### 39. Match the author's level of formality

An engineering blog can be conversational without being casual, and technically dense without becoming academic.

Do not insert slang, jokes, enthusiasm, or informal expressions simply to make the article sound human.

---

### 5. Evidence and technical credibility

#### 40. Show rather than assert

Prefer observable behavior and measurements over qualitative judgments.

**Avoid:**
> The memory system demonstrates superior contextual understanding.

**Prefer:**
> Both agents received the correction. The raw log agent repeated the mistake seven questions later, while the other retrieved the corrected rule.

#### 41. Preserve results that weaken the argument

Do not remove inconvenient measurements or reframe every disadvantage as an advantage.

**Avoid:**
> The additional investment in memory enables significantly better learning outcomes.

**Prefer:**
> Hindsight scored .515 against .333, but it also cost $0.064 per question against $0.004.

#### 42. Acknowledge ties without qualification gymnastics

If results are effectively equivalent, say so.

**Avoid:**
> While the accuracy improvements are modest, Hindsight demonstrates a compelling competitive advantage.

**Prefer:**
> For finding facts, Hatchery is right; it's a tie.

#### 43. Distinguish evidence from interpretation

Make clear what the experiment measured and what the author believes explains the measurement.

**Avoid:**
> Learned memory prevents weak models from repeating mistakes.

**Prefer:**
> In the traces we inspected, Haiku sometimes repeated an incorrect method even after retrieving its correction. Consolidating that correction into a rule appears to help.

#### 44. Do not overstate the generality of results

A finding from one model, dataset, benchmark, or workload does not automatically generalize.

**Avoid:**
> Memory systems make small models perform like frontier models.

**Prefer:**
> On CL Bench, Haiku with Hindsight scored above Sonnet using the raw log.

#### 45. Distinguish measured results from projections

Make the assumptions behind extrapolations explicit.

**Avoid:**
> Hindsight becomes more cost-effective after 9,000 questions.

**Prefer:**
> At the measured cost per question, the initial $11 would be recovered after about 9,000 questions. We only ran 600.

#### 46. Preserve experimental uncertainty

Do not turn noisy measurements into definitive claims.

**Avoid:**
> Increasing the recall budget improves accuracy.

**Prefer:**
> The first run improved by three points, but the repeat run came in lower. The difference is within run-to-run variance.

#### 47. Explain negative results

Failed approaches are often more interesting than successful ones, particularly when they reveal something about the system.

**Avoid:**
> The alternative configuration delivered suboptimal performance.

**Prefer:**
> We also told the agent to look up the customer before acting. It made more calls, cost more, and scored 91%.

#### 48. Acknowledge methodological limitations directly

Explain experimental compromises without hiding them behind polished language.

**Avoid:**
> Latency measurements were normalized to ensure a fair comparison.

**Prefer:**
> Our client reached the Hindsight server over the internet, adding 0.3 to 0.7 seconds per recall. We report both the adjusted and end-to-end times.

#### 49. Avoid universal claims without sufficient evidence

Replace unsupported statements about entire industries, fields, or categories with appropriately scoped observations.

**Avoid:**
> No public benchmark tests background agents.

**Prefer:**
> We couldn't find a public benchmark that tested what we wanted.

#### 50. Do not silently strengthen technical claims

Humanization must not change the underlying meaning, causality, confidence, scope, numerical results, or attribution.

Preserve distinctions such as:
- Observed versus inferred.
- Average versus median.
- Correlation versus causation.
- One experiment versus a general finding.
- Measured performance versus estimated performance.

Flag inconsistencies for the author rather than silently resolving them.

---

### 6. Intellectual personality

#### 51. Allow disagreement without manufacturing conflict

A technical disagreement does not need to become a dramatic confrontation.

**Avoid:**
> This fundamentally challenges Hatchery's entire premise.

**Prefer:**
> The post gets a lot right. Our disagreement is with the benchmarks.

#### 52. Acknowledge the author's incentives

Be transparent about commercial interests, affiliations, or existing positions.

**Avoid:**
> We conducted a comprehensive and unbiased evaluation.

**Prefer:**
> We build one of those memory systems, so read what follows with that in mind.

#### 53. Give competing approaches genuine credit

Do not treat acknowledgment of another approach as merely a setup for explaining why it is inferior.

**Avoid:**
> Although raw logs have some advantages, learned memory ultimately provides a superior solution.

**Prefer:**
> We expected the cheaper model to forget to search, but when explicitly instructed to do so, it matched Hindsight's accuracy.

#### 54. Avoid performative humility

Do not repeatedly announce that the author is being honest, objective, transparent, or humble. Demonstrate those qualities through the evidence.

**Avoid:**
> To be completely transparent, we must acknowledge that our solution is not perfect.

**Prefer:**
> Without the pause between tickets, Hindsight lost about three points of accuracy.

#### 55. Include interdisciplinary references only when meaningful

References to philosophy, neuroscience, history, mathematics, or literature should contribute to the author's reasoning.

Do not insert them simply to make an article appear intellectually sophisticated.

**Avoid:**
> This echoes the ancient philosophical distinction between knowledge and wisdom.

**Prefer:**
> Remove the reference unless the distinction materially changes the technical argument.

#### 56. Permit genuinely interesting tangents

An authentic technical article does not need every observation to reinforce its central thesis.

Keep side findings when they reveal something interesting about the technology, even if they do not favor the author's position.

#### 57. Prefer specific curiosity over generic enthusiasm

**Avoid:**
> We're incredibly excited about what the future holds for agent memory.

**Prefer:**
> We'd like to know whether a stronger consolidation model can solve the retrieval failures we saw in the 1,000-ticket run.

#### 58. Do not make the author sound omniscient

Allow questions, uncertainty, incomplete understanding, and provisional explanations.

**Avoid:**
> The optimal memory architecture depends on three fundamental dimensions.

**Prefer:**
> For this study, we found it useful to distinguish agents by their time budget, model, and volume of executions.

---

### 7. Editing discipline

#### 59. Prefer deletion over rewriting

When a sentence exists only for emphasis, transition, decoration, or repetition, remove it rather than replacing it with another sentence serving the same unnecessary function.

**Before:**
> The price is time to learn. Each ticket waited for Hindsight to finish writing and consolidating.

**After:**
> Each ticket waited for Hindsight to finish writing and consolidating.

#### 60. Do not rewrite good sentences unnecessarily

Preserve passages that already communicate clearly and reflect the author's voice.

The objective is not to maximize the number of edits.

#### 61. Edit patterns, not individual keywords

No individual word, punctuation mark, sentence structure, or rhetorical device proves AI authorship.

A sentence may sound natural in isolation but artificial when the same pattern appears repeatedly throughout an article.

Evaluate the cumulative effect.

#### 62. Preserve technical density

Human writing does not need to be simplified for a general audience.

If the intended reader understands SQL, model inference, token budgets, or distributed systems, retain the appropriate terminology and complexity.

#### 63. Preserve useful repetition

Not all repetition is bad. Important technical definitions, references to earlier findings, and reminders needed to interpret later results may be necessary.

Remove repetition that merely reinforces a message, not repetition that improves comprehension.

#### 64. Avoid unnecessary expansions

Do not add explanations, examples, analogies, background sections, or summaries unless they materially improve the article.

A shorter article is often more authentic because fewer sentences exist solely to guide or persuade the reader.

#### 65. Preserve the author's intent and identity

Do not replace an opinionated engineer with a neutral academic, a researcher with a marketer, or a practitioner with a generic professional narrator.

Humanization should reveal the author's voice, not replace it.

#### 66. Know when to stop

Once the article is clear, credible, and natural, stop editing.

Repeated attempts to optimize the prose can introduce a new kind of artificial uniformity.

The goal is an article that sounds like someone communicating their work, not an article in which every sentence has been optimized to sound human.

---

### 8. Formatting and typography

#### 67. Avoid excessive bold text

Do not bold the main takeaway of every paragraph. Let the reader determine what is important.

**Avoid:**
> The results show that **learned memory significantly reduces costs** while maintaining **comparable accuracy**.

**Prefer:**
> Learned memory reduces costs while maintaining comparable accuracy.

#### 68. Do not use bold as a substitute for good writing

If a sentence requires bold formatting to communicate its importance, reconsider its construction or placement.

**Avoid:**
> The most important finding is that **search latency is not the bottleneck**.

**Prefer:**
> The searches themselves took less than half a second. Nearly all the additional latency came from model calls.

#### 69. Reserve bold for functional emphasis

Bold is appropriate for introducing important definitions, highlighting critical warnings, or improving navigation in dense reference material.

**Acceptable:**
> **Write-time consolidation** refers to extracting and updating knowledge when new information is stored.

Do not bold ordinary technical terms merely because they are relevant to the topic.

#### 70. Use italics for genuine linguistic emphasis

Italics should reflect how the author would emphasize a particular word when speaking, or follow established conventions for titles and terminology.

**Avoid:**
> The system doesn't just *remember* information; it *learns* from it.

**Prefer:**
> The question isn't whether the agent can find the correction, but whether it can apply it.

Do not repeatedly italicize opposing concepts to manufacture rhetorical contrast.

#### 71. Avoid combining emphasis styles

Do not combine bold, italics, capitalization, and punctuation to amplify ordinary statements.

**Avoid:**
> This is ***exactly*** why memory matters!

**Prefer:**
> This is where consolidation helped in our experiments.

#### 72. Prefer paragraphs over bullet points

Use prose when ideas form a connected argument. Use lists when the information is genuinely enumerable.

**Avoid:**
> Raw logs have several limitations:
> - Higher inference costs.
> - Repeated searches.
> - Increased latency.

**Prefer:**
> The raw log agent searches several times per question, and every result goes back into the model. That increases both inference costs and latency.

#### 73. Avoid bold labels inside every bullet point

The pattern of a bold introductory phrase followed by an explanation is particularly common in AI-generated writing.

**Avoid:**
> - **Accuracy:** Both systems perform similarly.
> - **Latency:** Hindsight responds faster.
> - **Cost:** Hindsight is cheaper.

**Prefer:**
> Both systems perform similarly on accuracy. The meaningful differences are latency and cost.

When a structured comparison is genuinely useful, consider a table instead.

#### 74. Do not force information into numbered lists

Numbered lists imply an order, ranking, sequence, or fixed set of items. Do not use them merely to organize ordinary arguments.

**Avoid:**
> Three reasons why memory matters:
> 1. Better learning.
> 2. Lower costs.
> 3. Faster responses.

**Prefer:**
> Memory changes the economics of retrieval, particularly when an agent repeatedly encounters similar tasks.

#### 75. Avoid excessive heading depth

Do not create a new heading for every small observation. Related ideas should usually belong to the same section.

**Avoid:**
> ## Results
> ### Latency
> #### Search latency
> #### Model latency
> #### Implications

**Prefer:**
> ## Interactive agents (DolphinBench)

Discuss search and model latency naturally within the section.

#### 76. Avoid heading–paragraph fragmentation

A series of headings followed by one or two sentences makes an article feel like a generated outline rather than continuous writing.

Group related observations into coherent paragraphs instead of giving each observation its own heading.

#### 77. Allow natural paragraph lengths

Do not put every sentence on its own line for dramatic effect.

**Avoid:**
> We expected search to be slow.
>
> It wasn't.
>
> The real problem was inference.
>
> And that changed everything.

**Prefer:**
> We expected the raw log to lose time in its searches. It doesn't: a log search takes 30 to 50 ms. Most of the time goes into the model calls that read the results.

#### 78. Do not force uniform paragraph lengths

Some ideas require a sentence; others require several. Paragraph length should follow the argument rather than an artificial readability rule.

Avoid producing a succession of paragraphs with identical length and structure.

#### 79. Avoid decorative blockquotes and callouts

Use blockquotes for actual quotations. Do not extract the author's own statements into visually prominent callouts simply to emphasize them.

**Avoid:**
> The real cost of memory isn't storage. It's thinking.

**Prefer:**
> Explain where the computation happens and support the explanation with measurements.

#### 80. Use tables when comparison is the actual task

Tables are useful for benchmark results, configuration comparisons, architectural differences, and structured measurements.

Do not convert nuanced arguments into tables merely to make the article easier to scan.

Use surrounding prose to explain mechanisms, limitations, and observations that the table cannot capture.

#### 81. Use inline code for technical semantics

Use backticks for identifiers, commands, filenames, configuration parameters, and code expressions.

**Acceptable:**
> The agent repeatedly queried `prc_usd` instead of calculating the price from `prc`.

Do not use inline code to highlight ordinary technical concepts such as memory, retrieval, or learning.

#### 82. Avoid decorative separators

Do not place horizontal rules between every section. Ordinary headings and paragraph spacing usually provide enough visual separation.

Use separators only when they communicate a meaningful structural boundary.

#### 83. Avoid decorative symbols and emojis

Do not use checkmarks, crosses, stars, arrows, or emojis as substitutes for explanation.

**Avoid:**
> ✅ Faster responses  
> ✅ Lower costs  
> ❌ Higher initial investment

**Prefer:**
> Building the memory costs $11 upfront. Subsequent requests are faster and cheaper.

Symbols may be appropriate in charts, legends, comparison tables, or documentation where they communicate information efficiently.

#### 84. Avoid marketing-style visual hierarchy

Do not make every important statistic oversized, bold, colored, or isolated from its context.

Measurements should be prominent when they help the reader understand the experiment, not because they favor the author's position.

Give unfavorable results comparable visual treatment.

#### 85. Avoid rhetorical capitalization

Do not capitalize ordinary concepts to make them appear like formal frameworks or named discoveries.

**Avoid:**
> The Four Dilemmas of Memory Architecture

**Prefer:**
> Decisions a memory system has to make

Use sentence case for headings unless the publication's established style requires otherwise.

#### 86. Keep links contextual

Place links where they naturally support a reference, claim, or technical explanation.

**Avoid:**
> Want to learn more? Check out our groundbreaking research here.

**Prefer:**
> The benchmark implementation is available in the repository.

Do not turn every reference into a call to action.

#### 87. Preserve the publication's existing visual identity

Do not impose a new formatting style on every article. Respect established conventions from the author's previous writing, documentation, or publication.

An engineering blog, research paper, personal essay, and API reference have different formatting needs.

#### 88. Apply the plain-text test

Imagine reading the article with all bold, italics, colors, and decorative formatting removed.

Does the argument still communicate its meaning and relative importance?

If not, improve the writing rather than restoring more emphasis.

#### 89. Format for navigation, not persuasion

Formatting should help readers locate information, distinguish different kinds of content, understand code, and compare measurements.

It should not continually direct the reader toward the author's preferred conclusion.

The default for narrative technical writing is ordinary, unformatted prose.

---

### Execution procedure

#### Pass 1: Understand

Read the entire article before editing.

Identify:
- The author's central argument and motivation.
- The intended audience.
- The technical claims and supporting evidence.
- The author's existing distinctive voice.
- The actual research or engineering process.
- The limitations and unresolved questions.

#### Pass 2: Remove artificial writing patterns

Identify repeated rhetorical contrasts, slogans, punchlines, decorative introductions, excessive parallelism, generic transitions, unnecessary terminology, redundant summaries, and decorative formatting (bold, bullets, callouts, emojis, separators).

Prefer deleting unnecessary material.

#### Pass 3: Recover intellectual authenticity

Identify existing evidence of discoveries, surprises, mistakes, failed approaches, debugging observations, and changes of direction.

Make these visible where they help explain the work.

If such information is missing, ask the author targeted questions rather than inventing it.

#### Pass 4: Improve the narrative

Connect experiments to the questions that motivated them. Let evidence lead to conclusions. Preserve uncertainty and inconvenient findings.

Make headings descriptive and allow sections to differ naturally in length and structure.

#### Pass 5: Protect factual integrity

Compare the revision with the original.

Verify that numerical results, technical terminology, attribution, citations, experimental conditions, scope, and confidence have not changed.

Flag any apparent contradictions or unsupported claims separately.

#### Pass 6: Read as a practitioner

Evaluate the article as someone knowledgeable about the subject.

Ask:
- Does this sound like someone who actually did the work?
- Can I understand why they investigated it?
- Do I learn something beyond the central conclusion?
- Does the author acknowledge what they got wrong?
- Am I being repeatedly told what to think?
- Are there passages that exist only to sound impressive?
- Does the article respect my technical knowledge?
- Would the author naturally say these things in a conversation with another engineer?

### Output

Return the revised article, preserving its original format, technical depth, citations, figures, tables, and code.

Separately identify:
- Significant structural changes.
- Potential factual inconsistencies.
- Missing first-hand details that could improve authenticity.
- Questions only the author can answer.

Do not include editorial commentary inside the revised article unless explicitly requested.

---

## Final standard

The finished article should feel like a knowledgeable person explaining something they investigated, including what they believed before, what they found, what surprised them, and what they still do not understand.

It should not feel like a language model trying to convince the reader that a predetermined conclusion is correct.

The goal is not less polished writing.

The goal is less manufactured writing.
