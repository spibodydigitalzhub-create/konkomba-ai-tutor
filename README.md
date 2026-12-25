# Konkomba AI Tutor

**Chat with an AI in Likpakpaln (Konkomba) or English — by text or voice.**
It understands both languages, remembers you during the chat, corrects your
Konkomba gently, teaches step by step, and quizzes you. It never invents words.

Built for **ForgeHacks December 2026** by **Nignantoni Nathaniel Ntefuni**
(Juashei, under Bimbilla, Ghana), founder of Spibody Digitalz Hub.
Slogan: *Building from scratch.*

## The problem

Likpakpaln, the language of the Bikpakpaam (Konkomba) people of northern
Ghana and Togo, has almost no presence in AI. A Konkomba child, student, or
diaspora family member who wants to learn or practise their mother tongue
cannot ask ChatGPT or any mainstream assistant — those systems do not know
the language, and when they answer at all, they invent words. A language that
AI cannot speak is a language the next generation is pushed away from.

## The solution

A working conversational AI tutor whose knowledge comes from a real native
speaker, not from scraping or guessing:

- **163 words and sentences taught directly by Nignantoni**, a native
  Likpakpaln speaker: greetings, family, numbers 1–20 and 100/thousand, school life, people,
  animals, colours, daily life, and full sentences — including cultural notes no dataset contains, for example
  *Uwumbor Ncheen si* (goodbye, literally "May God accompany you"),
  *Awuin bi men?* (how are you, literally "how is your body?"), and the fact
  that yes/no are sounds (*mm/ehn*, *nn nn*), with *Debii* adopted from Twi.
- **31 Bible vocabulary entries and short phrases** from the Likpakpaln Bible
  (see Sources & credits), each clearly marked "Bible" in the app.
- **38 online vocabulary entries** from credited public sources (Wikipedia,
  Zosha, Terraverba), each clearly marked "Online" in the app. Nignantoni's
  taught words remain the main authority.

## Features

- **Bilingual chat** — talk in Likpakpaln or English; it understands both and
  replies naturally, with follow-up questions.
- **Conversation memory** — tell it your name (*My name is …* or
  *Mayinbil nsen …*) and it remembers and uses it; ask *"What is my name?"*
- **Gentle correction** — type *Adon* and it corrects you to **Adoon**
  (good morning) with meaning and a retry prompt. Say *"Correct me"* and send
  any Konkomba sentence for checking.
- **Step-by-step teaching** — *"Teach me step by step"* walks one word at a
  time (greetings, family, numbers, school, Bible, sentences).
- **Quiz in chat** — *"Quiz me"* asks, checks your answer, keeps your score.
- **Translation both ways** — *"How do you say mother?"*,
  *"What does Ani Litunl mean?"*, *"Count to 20"*, *"Who is Jesus?"*
- **Voice** — microphone input and spoken replies (Web Speech API), hardened
  for Android Chrome, with honest status and permission guidance.
- **Community learning** — if a word has not been taught yet, the tutor says
  so honestly and invites you to teach it
  (`teach: Likpakpaln word = English meaning`); it remembers it on your device.
- **Dictionary, flashcards and quiz tabs**, searchable by category.
- **Light / dark / auto theme**, bold professional black-violet-white design,
  SVG vector icons, phone-first, works offline as a single file.

## How it works

A single self-contained `index.html` (no build step, no server, no API keys).
The conversational engine combines intent detection (greet, name, feelings,
school, family, numbers, Bible, translate, correct-me, teach-me, quiz-me),
session memory and context, varied natural replies with follow-ups, and
edit-distance spelling correction over the 232-entry dictionary.
Unknown words are refused honestly with the closest known suggestions —
the tutor will not invent Likpakpaln.

Honest limits: this is a focused conversational AI over a curated,
native-speaker-taught dictionary — not a general large language model.
That honesty is the point: every word it says is real.

## Run it

Open `index.html` in any modern browser (Chrome on Android recommended for
voice; voice needs an `https://` page and microphone permission).
No internet, account, or installation needed for chat.

Try: `Adoon` · `Adon` (see the correction) · `My name is Ama` ·
`What is my name?` · `Quiz me` · `Teach me step by step` · `Correct me` ·
`How do you say mother?` · `Yesu a marwin`

## Sources & credits

- **Taught words (163):** taught by native speaker **Nignantoni Nathaniel
  Ntefuni** (Juashei, Bimbilla) — greetings, family, numbers, school,
  sentences, pronunciations and cultural notes.
- **Bible entries (31, marked "Bible"):** short vocabulary and short phrases
  only, from the Likpakpaln (Konkomba) Bible, *Uwumbɔr aagbaŋ*,
  © 2014 Wycliffe Bible Translators, Inc., licensed **CC BY-NC-ND**.
  Noncommercial learning only. No large Bible text corpus is embedded or
  redistributed. English glosses are given only where supported by parallel
  Bible passages (e.g. Lord's Prayer, Luke 11:2–4; Beatitudes, Matthew 5)
  or known names. Uncertain words were omitted rather than guessed.
- **Online entries (38, marked "Online"):** vocabulary from
  [Wikipedia, "Konkomba language"](https://en.wikipedia.org/wiki/Konkomba_language)
  (CC BY-SA), [Zosha Likpakpaanl school vocabulary](https://quiz.zosha.net/likpakpaanl/school),
  and [Terraverba Konkomba word list](https://terraverba.org/languages/konkomba-konk1269/).
  Each entry notes its source in the app.

## Roadmap

1. Grow the dictionary with more native-speaker batches (daily verbs, time,
   places, feelings, church, market, numbers to 100) and community teaching.
2. Native-speaker recorded pronunciation for every word.
3. Connect a real large language model grounded **only** in the verified
   dictionary (retrieval-augmented), so free conversation stays truthful.
4. WhatsApp and offline Android app versions for Juashei/Bimbilla classrooms
   and churches; teacher dashboard for schools.

## Author

**Nignantoni Nathaniel Ntefuni** — founder, Spibody Digitalz Hub, Bimbilla,
Ghana. Graphic designer, content creator, and full-stack developer building
from scratch, with a dream to make the Konkomba people known to the world.

*Building from scratch. We never get tired.*
