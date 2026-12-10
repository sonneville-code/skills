---
name: unslop
description: Cut AI tells from writing that leaves the chat. Use when drafting or editing docs, READMEs, commit messages, PR text or notes, in English or Bahasa Indonesia, and as the last pass of `voice` on messages to people.
---

# Unslop

Edit text to remove AI patterns. Scan for the patterns below, then rewrite. Preserve meaning and match the intended tone.

Rule numbers are stable ids that other skills cite. A removed rule leaves a gap.

3. No trailing "-ing" phrases that add no fact ("highlighting...", "ensuring...").
5. No vague attributions ("experts believe"). Name the source or delete.
7. No AI vocabulary: additionally, crucial, delve, enhance, foster, landscape, pivotal, showcase, testament, underscore, vibrant.
8. Say "is" or "has", not "serves as", "stands as", "boasts", "features".
9. No "not just X, but Y". State the point.
10. Don't force ideas into threes.
11. One name per thing. Repeat it.
12. No "from X to Y" unless X and Y sit on a real scale.
13. No em dashes, en dashes, or hyphens used as dashes, and no parentheses in their place. Use a period or a comma.
14. A colon goes before a list or an example, never mid-sentence as a connector.
15. Don't bold every proper noun or acronym.
16. No bold label and colon that restates its line ("**Performance:** Performance improved..."). A bold lead-in that ends in a period and adds new detail is fine.
17. Sentence case headings.
18. No decorative emojis.
19. Straight quotes.
20. No chatbot phrases ("I hope this helps!", "Let me know if...").
22. No praise or agreement openers. Respond directly.
23. Cut filler. "In order to" becomes "to". Delete "it is important to note that".
24. One hedge at most: "may".
25. No generic conclusions. State specific plans or facts.
26. No abstract metaphor nouns: substrate, wedge, vector, nexus, primitive, harness, surface, scaffolding, paradigm, ratchet, north star, flywheel. Use the concrete word.
27. Say what it does, not how it feels. Name the mechanism or the number. Cut a sentence that could appear unchanged in another project's docs.
28. One idea per sentence. Split a sentence the reader has to reread.
29. Active voice. Name the actor unless it is unknown or doesn't matter.
30. Cut adverbs or use a stronger verb. Give the number.
31. Use the plain word: "use", not "utilize" or "leverage".
32. No metaphor, aphorism, personified code, or figurative verb where a literal phrase exists.
33. Write whole sentences with their articles and verbs. Spell out arrows and abbreviations.

## Additions

Rules 40 and up extend the base list. They keep the same stable-id contract.

40. Messages (WhatsApp, Mattermost, email to staff) are short bullets or two to three short lines. No headings, no report structure.
41. Ask the reader to check before assuming work is needed. "Please check the archive first" comes before "schedule a new photo shoot". Propose the action only for items confirmed missing.
42. Bahasa Indonesia register follows the reader. Clients and older contacts: "Bapak/Ibu", full sentences, polite closings such as "Terima kasih". Team and peers: casual, "kamu" or first names, no stiff formal phrasing.
43. Write Indonesian as Indonesians write it. Skip word-for-word English idioms and literal calques. Common English tech terms (deploy, bug, website) stay in English.
44. One language per sentence. Mixing across sentences is fine when the reader mixes.
45. Numbers carry their unit and currency: "Rp 14,4 juta", "NT$ 3.000", "15 menit".
