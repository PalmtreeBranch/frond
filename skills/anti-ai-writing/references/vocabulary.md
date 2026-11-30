# Vocabulary lists

These words are not wrong. They appear far more often in LLM output than in human text of the same genre, so a cluster of them reads as machine-written. Use one on purpose when it is the right word. Treat three or more in one paragraph as a strong tell (pattern D1 in [`patterns.md`](./patterns.md)).

Tells drift. When people start to notice a word, newer models use it less and other words rise. Review this file every few months against new model output.

## By model era (approximate)

| Era | Typical words and phrases |
| --- | --- |
| GPT-4 era (2023 to mid-2024) | delve, tapestry, testament, pivotal, crucial, intricate, meticulous, underscore, garner, bolster, boasts, vibrant, realm, interplay, enduring, "a rich tapestry", "it's important to note", "In conclusion" |
| GPT-4o era (mid-2024 to 2025) | align with, enhance, fostering, showcase, seamless, robust, comprehensive, insights, "valuable insights", "plays a crucial role" |
| 2025 to mid-2026 | highlighting, underscoring, "independent coverage", elaborate copula avoidance ("serves as", "stands as"), "Y rather than X" |
| Mid-2026 onward | leverage, multifaceted, prioritize, "should be treated as X rather than Y", shorter sentences and more periods |

## Measured excess words

Kobak et al. (Science Advances 2025) counted words whose frequency jumped in 15 million PubMed abstracts after ChatGPT launched. The steepest rises: "delves" (about 28 times the expected rate), "underscores" (about 14 times), "showcasing" (about 11 times). Their marker set: across, additionally, comprehensive, crucial, enhancing, exhibited, insights, notably, particularly, within.

Several of these are normal in technical writing ("within", "across", "findings"). Flag them only in clusters.

Reinhart et al. (PNAS 2025) found ChatGPT models used "tapestry" and "camaraderie" about 150 times more than humans in the same genre, and Llama models used "unease" 60 to 100 times more. Both favored "palpable" and "intricate".

## Replacement table

| Avoid | Use instead |
| --- | --- |
| delve into, dive into, dive deep | look at, cover, work through, or start with the content |
| leverage (meaning use) | use |
| utilize | use |
| showcase | show |
| robust | the real property: tested, fast, handles X |
| seamless, seamlessly | describe what the user actually does, or delete |
| comprehensive | complete, or name the scope |
| crucial, pivotal, vital | important, or say why it matters |
| enhance | improve, or the specific change |
| foster | build, encourage, or the specific action |
| multifaceted | name the facets |
| groundbreaking, revolutionary, transformative, game-changer | say what changed |
| realm, landscape (metaphorical) | field, market, area |
| testament to | shows |
| boasts | has |
| serves as, stands as | is |
| in order to | to |
| when it comes to | about, for, or delete |
| at its core | delete |
| moving forward, going forward | from now on, next, or delete |
| unlock, elevate, empower | the concrete outcome |

## Stock phrases to cut on sight

- it's worth noting that, it's important to note that
- in today's world, in today's fast-paced landscape, in an ever-evolving
- navigate the complexities of
- needless to say, that being said, first and foremost
- a testament to, plays a crucial role in, stands as a
- I hope this helps, let me know if you have any questions
- In summary, In conclusion, Key takeaways (on short text)

## Swedish

The English list does not catch Swedish tells. The same habits appear in Swedish form.

| Undvik | Skriv hellre |
| --- | --- |
| avgörande, spela en avgörande roll, nyckelroll | viktig, eller säg varför |
| det är värt att notera, det är viktigt att notera | stryk |
| i dagens samhälle, i dagens snabba värld, i en värld där | stryk, eller ge det faktiska sammanhanget |
| när det kommer till | om, för, eller stryk |
| sömlös, smidig (överanvänt) | beskriv vad användaren faktiskt gör |
| robust, kraftfull, unik lösning, kraftfullt verktyg | den konkreta egenskapen |
| banbrytande, revolutionerande, lyfta till nästa nivå | vad som faktiskt ändrades |
| utforska hur, dyka djupare i | titta på, gå igenom, eller börja med innehållet |
| skräddarsydd, helhetslösning, optimera (utan objekt) | säg vad som anpassas eller förbättras |
| Det handlar inte bara om X, utan om Y | säg Y |
| Sammanfattningsvis, Avslutningsvis (på korta texter) | stryk |
| Hoppas detta hjälper! Hör av dig om du har frågor. | stryk, eller en konkret nästa åtgärd |

Swedish punctuation: a spaced en dash (*tankstreck*) is normal Swedish typography, so keep it. An em dash in Swedish text is an anglicism and usually a tell. For other Swedish rules (`du`, compound nouns as one word, *klarspråk*), see the Swedish profile in [`../../locale-craft/references/language-profiles.md`](../../locale-craft/references/language-profiles.md).
