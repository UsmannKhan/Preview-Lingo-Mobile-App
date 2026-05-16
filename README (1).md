# Lingo: A Mobile Language-Learning App

*A React Native app built around a question that ended up shaping the whole project: when does AI help, and when does it just get in the way?*

---

## TL;DR

Built Lingo, a React Native + Expo mobile app for learning Spanish, French, or German. Three core modes: flashcards, quizzes, and AI conversation practice powered by Google's Gemini API. The interesting design problem wasn't the AI integration itself. It was figuring out how much of the app should be AI-generated and how much should be structured, hand-built content. The first version leaned on AI for everything. Testing showed that was the wrong call.

**Stack:** React Native, Expo, JavaScript, Google Gemini API, AsyncStorage
**Scope:** Around 30 modules across screens, services, components, and constants. 45 unit tests in Jest.
**Context:** Final project for the Mobile Development module, BSc Computer Science (University of London)

---

![Lingo's home screen with daily tasks and quick actions for Chat, Flashcards, and Quiz](./lingo-home-screen.png)

*Lingo's home screen. A daily-tasks system replaces the more typical "passive stats" home screen, giving the user a concrete starting point each session. The three core modes — chat, flashcards, quiz — are one tap away.*

---

## The product question

You can build a language app two ways. Make it structured: ordered lessons, fixed quizzes, the same content for everyone (Duolingo's model). Or make it open-ended: pure AI conversation, generate whatever the user asks for, no fixed curriculum (a thin ChatGPT wrapper). Both approaches have problems. Structured apps can't adapt to what an individual learner wants. Open-ended apps give you no sense of progress or where to start.

The product question for Lingo was whether you could do both at once.

## What I shipped

Three core modes, all keyed by language so the same architecture supports Spanish, French, and German:

- **Flashcards** along a structured eight-lesson path where each lesson builds on the last (greetings before numbers before shopping), plus AI-generated custom decks for any topic the user wants to explore.
- **Quizzes** in five question formats (multiple choice, true/false, type-the-answer, fill-in-the-blank, match pairs), generated either from offline preset data or via the AI for custom topics.
- **AI chat** with scenario-based conversations: ordering at a restaurant, going to a job interview, asking for directions. Gemini returns each response as structured JSON containing the message, a translation, an optional grammar tip, and three contextual quick replies for beginners.

Native mobile features show up where they matter. Card flip animations and swipe gestures with PanResponder. Haptic feedback on answers. Text-to-speech for pronunciation. Locally scheduled notifications for daily practice reminders.

## What I almost shipped

The first version of Lingo had AI doing everything. Flashcards generated on demand. A dedicated "Learn" tab where users picked a topic and had content created from scratch. The wireframes had five bottom-navigation tabs and I was excited about it.

Reading through those wireframes from the perspective of different user types (a complete beginner, a regular Duolingo user, someone who'd given up on language apps), one problem kept surfacing: nowhere in the app was there a clear answer to "where do I start?" Open the app for the first time and what do you do? Pick a random topic and let the AI generate something? That isn't a course. It's a vocabulary generator.

So I cut the Learn tab entirely, collapsed the navigation from five tabs to four, and added a structured eight-lesson learning path with ordered prerequisites. AI generation stayed, but as a supplement to the curriculum rather than the foundation.

This was the project's central design call. Pure AI gave more flexibility but worse pedagogy. Pure structure gave a clearer path but no personalisation. The hybrid model gave both.

## Engineering details worth noting

![Lingo's AI chat screen showing a restaurant scenario in Spanish, with a grammar tip callout and quick reply suggestions](./lingo-chat-screen.png)

*The chat screen in action. Translation box under each AI message, a grammar tip when the user makes a mistake (here, suggesting "reserva" as more natural than "reservación" in Spain), and three quick replies along the bottom for beginners who don't know what to type yet. All of it comes back from Gemini as structured JSON.*

**The AI integration is structured, not freeform.** Gemini's `responseMimeType` parameter forces the API to return JSON matching a schema (message, translation, grammar tip, quick replies). Parsing is a single `JSON.parse` with a fallback to raw text if it ever fails, rather than regex on free-form output. Small detail, but it's the difference between an AI feature that works reliably and one that breaks every time the model produces something slightly off-format.

**Multi-language support was baked in from the start.** Flashcard data, chat opening messages, system prompts, and text-to-speech configurations are all keyed by language. Adding French and German after Spanish needed only new data files, no code changes.

**The offline quiz generator was a small algorithmic project of its own.** Five question types from flat vocabulary data, with cross-topic distractors for multiple choice, a per-language stop-word list that stops fill-in-the-blank from blanking out articles like "el" or "la", and shuffled answer columns for match pairs.

**Forty-five unit tests in Jest across eight feature areas.** Focused on pure logic: onboarding validation, AI response parsing on malformed input, quiz shuffle correctness, time formatting, daily task routing. Edge cases handled deliberately rather than as afterthoughts — empty arrays, null and undefined values, unknown inputs defaulting rather than throwing.

## What I'd do differently

Spaced repetition (SM-2 or similar) so cards the user struggles with come up more often. A post-conversation summary screen showing vocabulary encountered and mistakes corrected. Cloud sync — the storage layer was already abstracted with this in mind, so swapping AsyncStorage for a cloud database would touch one file.

## Stack

React Native, Expo, JavaScript. Google Gemini API for AI generation. AsyncStorage for local persistence. React Navigation (`createNativeStackNavigator`), `expo-speech`, `expo-haptics`, `expo-notifications`, `expo-linear-gradient`. Jest for unit testing.

---

## Code access

Source code and the full project report live in a private repository. Happy to share full access with recruiters or hiring managers on request.

---

*Built as the final project for the Mobile Development module, BSc Computer Science (University of London).*
