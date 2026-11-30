# Pattern catalog

Each pattern has a tier (**S** = strong, act on one sighting; **W** = weak, act only in a cluster of two or more unrelated tells), a signal, and a fix. Fix by putting something truer in place, never by leaving a hole. If the truer thing is a fact you do not have, ask or leave `[NEEDS: ...]`.

## A. Content inflation

| # | Tier | Pattern | Signal | Fix |
| --- | --- | --- | --- | --- |
| A1 | S | Inflated significance | "stands as a testament to", "plays a pivotal role in", "setting the stage for", "a lasting legacy" | State what it did, with a date or number, and let the reader judge. |
| A2 | S | Category label for a fact | "a leading provider", "a seasoned expert", "premium quality" | The fact the label hides: years, counts, specs, names. |
| A3 | S | Vague authority | "experts say", "studies show", "observers note", "many believe" | Name the source, or cut the claim. |
| A4 | S | Notability listing | "featured in major outlets", "widely covered by trade publications" | Name the outlet and what it said, or cut. |
| A5 | S | Formula outlook | "Despite these challenges, X continues to thrive", a "Future Outlook" section | Keep a real challenge with its specifics. Drop the template. |
| A6 | W | Vague association | "associated with", "in connection with", "linked to" | Say the actual relation: built, caused, funded, sold. |
| A7 | W | Promotional tone | "nestled in the heart of", "boasts a vibrant", "breathtaking" | Plain description with one concrete detail. |
| A8 | S | Influence on "the conversation" | "has shaped discussions about", "sparked a broader reflection" | Name one concrete change, or cut. |

## B. Staging and rhetoric

| # | Tier | Pattern | Signal | Fix |
| --- | --- | --- | --- | --- |
| B1 | S | Staged contrast | "It's not X, it's Y", "not just X, but Y", "Y rather than X" when nobody said X | State Y. Mention X only if someone actually believes it. |
| B2 | S | Arguing with no one | Rebutting an objection the reader never raised | Delete the straw man. |
| B3 | S | Staged run-up | "Here's the thing:", "The kicker?", "Honestly?", "The hard part is this:" | Say the thing. |
| B4 | S | Hook question | "Ever wondered why...?" answered in the next line | State the answer as the opening. |
| B5 | S | False scarcity | "What nobody tells you", "the mistake everyone makes" | Use only with real insider knowledge, and then show it. |
| B6 | S | Moral closer | A last line that restates the point as an aphorism: "In the end, it's about trust." | End on the last real point. |
| B7 | S | Emotion costume | "What surprised me most was", "I was fascinated to discover" | Show the surprising fact. Let the reader feel it. |
| B8 | S | Forced triad | "fast, reliable, and scalable", three examples where one is padding | Keep the items that carry weight. Two is fine. One is fine. |
| B9 | W | Repeated openers | Three sentences in a row that start "This", or "By doing X" | Rebuild the sentences around different subjects. |
| B10 | S | Corrective framing | "should be treated as X rather than Y", "is best understood as" | Say what it is. |

## C. Grammar

| # | Tier | Pattern | Signal | Fix |
| --- | --- | --- | --- | --- |
| C1 | S | Participle tail | "..., highlighting the importance of X", "..., reflecting a broader trend" | Cut the tail, or give it its own sentence with a subject. |
| C2 | W | Nominalization pile | "the implementation of", "provides an explanation of", "conduct an assessment" | Turn the noun back into a verb: "implemented", "explains", "assess". |
| C3 | S | Copula avoidance | "serves as", "stands as", "boasts", "features" meaning has | "is", "has". |
| C4 | W | Stacked qualifiers | "a potentially significant and largely positive impact" | One precise qualifier, or none. |
| C5 | W | Elegant variation | The same thing called "the company", "the firm", "the organization", "the brand" | Pick one name and keep it. |
| C6 | W | Hedge words | "perhaps", "could potentially", "generally speaking", "it depends" | Cut, or make the caveat specific. |

Note: do not "fix" agentless passives by reflex. Instruction-tuned models already under-use them compared to people.

## D. Vocabulary

| # | Tier | Pattern | Signal | Fix |
| --- | --- | --- | --- | --- |
| D1 | S | List-word cluster | Three or more words from [`vocabulary.md`](./vocabulary.md) in one paragraph | Replace each with the plain word or the specific claim. |
| D2 | W | Single list word | One "crucial" in 800 words | Leave it if it is the right word. |
| D3 | S | Stock phrase | "it's worth noting that", "in today's fast-paced world", "when it comes to", "at its core" | Delete. The sentence nearly always survives. |
| D4 | W | Filler connective | "moreover", "furthermore", "additionally" at the start of every paragraph | Hard cut, or "and", "but", "so". |

## E. Rhythm

| # | Tier | Pattern | Signal | Fix |
| --- | --- | --- | --- | --- |
| E1 | W | Metronome | Every sentence 15 to 25 words, every paragraph 3 to 4 sentences | Vary length on purpose. |
| E2 | W | Bridge everything | A smooth transition between every pair of points | Hard cuts where the points are separate. |
| E3 | W | Em dash as universal joint | Em dashes where a comma, colon, or period fits | Rewrite the sentence. Match the voice sample if the writer uses them. |
| E4 | W | Ellipsis mood | "..." to signal reflection | Cut. |

## F. Formatting

| # | Tier | Pattern | Signal | Fix |
| --- | --- | --- | --- | --- |
| F1 | S | Bullets for reasoning | An argument split into bullets with bold lead-ins | Prose paragraphs. |
| F2 | W | Decorative bold | Bold on phrases that are not warnings or terms | Remove. |
| F3 | S | Decorative headings | Title Case, emoji, arrows, or a heading on every short paragraph | Sentence case, fewer headings. |
| F4 | S | Heading echo | First sentence restates the heading | Start with the content. |
| F5 | S | Summary section | "In summary", "In conclusion", "Key takeaways" on short text | Delete. |
| F6 | W | Curly quotes in plain-text or code contexts | Smart quotes in Markdown, commit messages, or code docs | Straight quotes. |
| F7 | S | Wrong markup for the medium | Markdown asterisks in an email, SMS, or CMS field that does not render it | Plain text. |

## G. Chatbot residue and artifacts

| # | Tier | Pattern | Signal | Fix |
| --- | --- | --- | --- | --- |
| G1 | S | Talking to the prompter | "I hope this helps", "Certainly!", "Great question", "Let me know if you'd like" | Delete. |
| G2 | S | Knowledge disclaimers | "As of my last update", "specific details are limited", "based on available information" | Delete, or get the fact. |
| G3 | S | Placeholders | `[Company Name]`, `[Year]`, `2025-XX-XX`, `INSERT_URL`, example.com links | Fill from verified facts, or flag as `[NEEDS: ...]`. |
| G4 | S | Tool artifacts | `utm_source=chatgpt.com`, `contentReference[oaicite:1]`, stray footnote return arrows | Strip. |
| G5 | S | Meta-writing | Writing about the document ("This article explores...") instead of the subject | Start with the subject. |
| G6 | S | Re-explaining known context | A reply that restates what the recipient just wrote | Answer first. |
| G7 | S | Unverifiable citations | References you cannot open, DOIs or ISBNs you did not check | Verify or remove. Never invent one. |

## H. Over-correction tells

These come from scrubbing AI text too hard. They are tells in their own right.

| # | Tier | Pattern | Signal | Fix |
| --- | --- | --- | --- | --- |
| H1 | S | Staccato | Paragraph after paragraph of fragments. "No fluff. Just results." | Let reasoning run in full sentences. |
| H2 | S | Anti-AI meta-claims | "No fluff", "Let's be real", "I'll be honest" | Delete. Show it instead. |
| H3 | W | Punctuation swap | Every em dash turned into a colon or semicolon | Rewrite the sentence, do not swap the mark. |
| H4 | S | Forced casualness | "Look,", "Okay, so", slang the writer never uses | Match the voice sample. |
| H5 | S | Fake imperfection | Deliberate typos, lowercase starts, broken grammar | Never add errors. |
| H6 | S | Lost nuance | Real uncertainty or a real caveat removed to sound confident | Restore it, stated precisely. |
| H7 | S | Borrowed opinion | A strong take the writer never held, added for "voice" | Remove, or ask the writer. |

## What is not a tell

Perfect grammar, formal register, a single transition word, missing citations, a legitimate list, or a well-placed passive. Text written before November 2022 is human by default. Judging by feel alone is close to chance, so look for clusters and edit for the reader, not for a verdict.
