# Claude.md — EduPlay Kids Fine-Tuning & Development Prompt

**Purpose**: This file provides complete context for AI coding assistants (Claude, Cursor, GitHub Copilot, etc.) to understand, improve, debug, or extend the EduPlay Kids web app in future iterations. Use this + the current `index.html` as the full codebase.

## 1. App Overview & Goals (Do NOT change core vision)
EduPlay Kids is a **pure HTML/CSS/JS single-file educational web app** for children **Kindergarten through 3rd grade**.

**Core Loop**:
- Kids complete short **Math or Reading quizzes** at their level.
- Every **correct answer = +1 minute** added to a persistent **Play Bank**.
- Earned time motivates them to play reward **mini-games** (Tic Tac Toe, Snake, Sea Battle).
- The app helps **advanced kids** (jump to higher levels for challenge) **and struggling kids** (start low, practice concepts, build confidence with instant feedback & gamification).

**Design Principles** (strictly follow/enhance):
- Extremely **kid-friendly**: Bright pastel colors, huge buttons, lots of emojis, encouraging language ("Great job, superstar! 🌟"), zero shame on wrong answers.
- **Self-contained & offline**: No CDNs, no external images/fonts/APIs after initial load. Works perfectly with `python -m http.server`.
- **Simple & delightful UX**: 4 main screens (Home / Learn / Play / Progress). Modals for games. Instant visual feedback + confetti.
- **Educational integrity**: Questions must stay age-appropriate and curriculum-aligned (see current questionBank). No adult topics.

## 2. Current Implementation Summary (as of July 2026)
- **Single file**: `index.html` contains ALL HTML structure, CSS (custom modern kid UI with gradients, rounded-3xl, shadows, flex/grid), and vanilla JS.
- **State Management**: Pure JS + localStorage (`playMinutes`, `stats` object with totalCorrect, quizzesDone, badges[]).
- **Screens** (show/hide via `.screen` class + JS `showScreen()`):
  - **Home**: Welcome + big "Start Learning" CTA + level preview cards.
  - **Learn**: Level selector (if not chosen) → Subject cards (Math/Reading) → Quiz interface (progress bar, question card, 4 big option buttons, instant feedback, explanation, Next/Finish).
  - **Play**: Play Bank display + "Start Play Session" (5/10/15 min buttons that deduct from bank + start countdown timer). 3 game cards that open modals.
  - **Progress**: Stats cards, earned minutes history feel, simple badges (unlocked dynamically), Reset button.
- **Quiz Engine**:
  - `questionBank` const with 3 levels × 2 subjects × ~7-8 MCQ questions each.
  - Random 5 questions per quiz run (shuffled).
  - Types: Mostly MCQ (4 options). Some count-with-emojis, simple arithmetic.
  - Scoring: +1 playMinute + confetti + stats update per correct.
  - Immediate feedback: Green/red highlight, explanation text, disabled options.
- **Games** (all in modals, pure JS):
  - **Tic Tac Toe**: 3x3 grid (divs), player X vs simple AI (prefers win/block then random). Win detection, restart.
  - **Snake** (Google Snake style): HTML5 `<canvas>`, classic mechanics (eat food, grow, walls/self collision). Arrow keys + on-screen D-pad. Score = apples. Pause/Start.
  - **Sea Battle**: 5x5 CSS grid (divs). Randomly places 3 ships (length 2-3). Click to bomb. Hit/miss feedback with colors + emojis. Win when all sunk. Shots counter.
- **Playtime System**: Bank shown in header always. Session timer (countdown) optional in Play screen (deducts minutes, big visible timer, "Play time active!" banner). Games playable independently too.
- **Polish**: Confetti JS function, cute mascot emoji (🦉), responsive (tablet-first), keyboard accessible for games, localStorage persistence, "Reset Progress" safety.

**Current Limitations / Known Gaps** (prioritize fixes in future work):
- Only ~7 questions per category → kids can memorize after repeats. Need **more variety + new questions** (target 15-20 per bucket).
- No **input-type questions** (e.g. type the sum) — all MCQ. Good for now but variety would help.
- **Snake AI** none (single player only). Sea Battle is solo puzzle.
- **No sound** (beeps/celebration) — add Web Audio API simple tones if wanted (still pure JS).
- **Timer in Play Session** is global (one at a time). Switching games mid-session is ok via modals.
- **No parent/teacher view** or printable reports.
- **Mobile touch** works but D-pad + canvas could be smoother.
- **No animations** beyond confetti and simple CSS transitions (add more sparkle?).
- **Accessibility**: Good contrast but could add ARIA, screen-reader friendly alt text for emojis (role="img").
- **No level locking** or "recommended level" based on performance.
- **Stats** basic — no per-level breakdown or streak counter yet.

## 3. Question Content Guidelines (for expansion)
When adding questions, follow these rules strictly:
- **Level 1 (K-1)**: Counting 1-10 with emojis, very simple +/− (result ≤10), shapes (circle/square), patterns (ABAB), letter sounds, basic opposites/rhymes, "which word starts with...".
- **Level 2 (2nd)**: +/− to 20 or 100, place value, intro time/money, short 2-3 sentence stories + "what happened next?", nouns/verbs/adjectives identification, spelling CVC words.
- **Level 3 (3rd)**: Multiplication tables (×2 to ×5 or ×10), simple division, intro fractions (½ vs ¼), multi-step word problems (1-2 steps), reading longer paragraph + inference/comprehension, fix punctuation/capitalization, synonyms.
- **Format**: Always positive, fun, emoji-rich where possible. 4 options max. Include short "explanation" for learning moment.
- **Balance**: ~50% Math, 50% Reading across levels. Avoid bias, keep inclusive/neutral.

Example good question:
```js
{
  question: "🍎🍎 + 🍎 = ?",
  options: ["2 apples", "3 apples", "4 apples", "5 apples"],
  correct: 1,
  explanation: "Two apples plus one more apple makes three apples! Great counting! 🍎"
}
```

## 4. Prioritized Enhancement Roadmap (for next sessions with Claude)
**High Priority (do these first)**:
1. **Expand questionBank** significantly (15+ per category). Add 2-3 new question types per level (e.g. drag-drop simulation via clicks, or "type answer" inputs for math).
2. **Improve Game Polish**:
   - Tic Tac Toe: Smarter AI (minimax easy level) or "Easy/Medium" toggle.
   - Snake: Add power-ups (golden apple = bonus points), better collision particles, mobile swipe support.
   - Sea Battle: Add difficulty (more/larger ships), "hint" button (costs 1 min?), win animation.
3. ** richer Play Session**: Allow pausing timer, multiple concurrent? Or "free play mode" vs "timed challenge mode".
4. **More delightful feedback**: Particle effects on correct answer, mascot reactions (change emoji based on score), streak counter ("3 in a row! 🔥").
5. **Badges & Achievements**: Expand the 3-4 current badges. Unlock based on milestones (e.g. "Math Whiz" after 20 correct in Level 3, "Playtime Pro" after 60 min earned). Show in Progress with nice icons.

**Medium Priority**:
- Add **4th game** (simple Memory Match pairs or "Spot the Difference" with emojis) to fulfill "variety".
- **Parent corner** (hidden toggle or separate modal): View total time spent learning vs playing, suggested next level, print progress.
- **Daily goal / streak**: "Complete 1 quiz today to keep your streak!"
- **Better onboarding**: First-time modal "How to earn playtime" with cute tutorial.
- **Theming per level**: Slight color shift (Level 1 pastel rainbow, Level 3 deeper adventure green).

**Low / Nice-to-have**:
- Web Audio API for correct/wrong sounds + win jingle (tiny pure JS synth).
- Full keyboard navigation everywhere + focus styles.
- Dark mode? (probably not — keep bright & cheerful).
- Export progress as JSON (for parents to save).
- PWA manifest (installable on tablet) — still single file possible.

## 5. Code Architecture Notes (keep clean)
- All logic in one `<script>` at bottom of `index.html`.
- Key functions to protect/enhance: `showScreen()`, `startQuiz(level, subject)`, `renderQuestion()`, `checkAnswer()`, `updatePlayBank()`, `launchGame(gameName)`, `startPlaySession(minutes)`, `createConfetti()`.
- Data: Keep `questionBank` at top — easy to edit.
- Modals: Use a reusable `.modal` + `.modal-content` with `showModal(name)` / `hideModal()`.
- CSS: Custom properties for colors (`--primary`, `--accent-yellow`, etc.) at `:root`. Keep kid-aesthetic (rounded-3xl, soft shadows, scale hover).
- **NEVER** introduce external CDNs, npm packages, or frameworks. Stay 100% vanilla.

## 6. Testing Checklist for Future Changes
- [ ] All 3 levels × 2 subjects load without error and show 5 questions.
- [ ] Correct answers always add exactly +1 to playMinutes and persist after refresh.
- [ ] Games launch in modal, are playable, and close cleanly (no console errors).
- [ ] Timer deducts correctly and stops at 0.
- [ ] Confetti appears on perfect quiz / game win.
- [ ] Reset button clears everything.
- [ ] Works on Chrome/Firefox/Safari (desktop + tablet simulation).
- [ ] No broken layouts on narrow screens.
- [ ] Questions feel fun and educational (read them aloud mentally).

## 7. How to Use This Prompt with Claude
Copy the entire content of this `claude.md` + paste the **full current `index.html`** into your chat with Claude (or use in Cursor composer).

Then say:
> "Here is the full EduPlay Kids codebase and spec. Please [specific task, e.g. 'add 10 new questions to Level 3 Math and improve the Snake game with power-ups and better mobile controls']. Keep everything pure HTML/CSS/JS. Follow the guidelines in claude.md exactly."

This file ensures continuity across multiple fine-tuning sessions.

---
**Current Status**: MVP complete and delightful for young kids. Ready for content expansion and game polish. Let's make learning magical! 🦉✨

*Last updated: July 18, 2026*
