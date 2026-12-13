---
name: voice
description: Draft a message, post or script that other people will read or hear, in the user's own voice, with the real facts and the reader's register. Use for WhatsApp, Slack, Mattermost or email messages, a pasted chat log that contains the user's own messages, replies to clients, staff, family or a marketing team, meeting or call scripts, talking points, and social posts. Docs and commit messages go to `unslop` directly.
---

# Voice

A draft for another person fails in three ways: facts left vague or guessed, the wrong register for the reader, and phrasing the user would never type. Fix all three before writing, then run `unslop`.

Personal data stays out of this skill. Read it from the profile (`$MOMENTUM_PROFILE`, else `~/.config/momentum/profile.md`):

- `voice`: a file of messages the user wrote and sent, grouped by language and reader.
- `people`: a file or folder with one short card per person or group the user writes to.

1. **Collect the facts first.** List every fact the message needs: names, numbers with their unit and currency, dates, links, item codes, what was agreed before. Pull them from the conversation, files and tools. Put any fact you cannot find into one batched question to the user. Never hand over a draft with a placeholder or a guessed number.
2. **Read the reader's card.** It holds the relationship, language, register (for example "Bapak/Ibu" or a first name), words and slang the reader uses, what they care about, and past friction. With no card, ask the three things that change the draft in one question: who the reader is to the user, which language, formal or casual. Offer to save the answers as a card.
3. **Copy the user's voice from samples, not from rules.** Find two or three sent messages to the same reader, or to a similar one, in `voice`. Match their length, greeting and sign-off, sentence particles ("ya", "kak", "dong", "lah"), emoji habit, and how they mix languages. When a sample conflicts with an `unslop` rule on punctuation, emoji or format, the sample wins for that reader. With no samples, write short and plain, and ask for one sent message to learn from.
4. **Write for the reader's job.** A script for a meeting or call is spoken: short sentences the user can say aloud, the ask early, and a line ready for the likely pushback. Open with the news or with what you need from them. Keep only what they need to act, and say who does what by when. Use the reader's names for things (their product names, their file names), not the user's internal terms.
5. **Run `unslop`** on the draft. Keep what step 3 set.
6. **Show the draft ready to paste** in a code block. Mark any fact you could not confirm. Sending waits for the user.
7. **Collect samples from pasted chats.** Whenever the user pastes a conversation that holds their own sent messages, for any task, save 2 or 3 that show a new reader, language or register to `voice`, under the matching section, word for word with typos kept. Skip messages already there, and leave out other people's words and anything private (codes, account details). Say what you saved in one line. This needs no approval: it is the user's own text in their own file, and they can delete a line.
8. **Learn from edits.** When the user changes the draft, or reports how the reader responded, offer to add that change to the reader's card or the sent message to `voice`. Show the exact line, and write it only after the user says yes.
