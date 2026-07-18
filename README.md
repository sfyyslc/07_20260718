# EduPlay Kids 🎓🕹️

**A fun, self-contained web app for kids (Kindergarten to 3rd Grade) to learn Math and English/Reading while earning playtime for mini-games!**

Built with **pure HTML, CSS, and JavaScript** — no external libraries, frameworks, or installs required. Fully offline-capable once served.

## 🌟 Vision & Features
- **3 Learning Levels** tailored to grade:
  - 🌱 **Level 1**: Kindergarten & 1st Grade (Sprouts)
  - 🌿 **Level 2**: 2nd Grade (Explorers)
  - 🌳 **Level 3**: 3rd Grade (Adventurers)
- **Subjects**: Math 🔢 and Reading 📖 (English)
- **Quiz System**: Age-appropriate multiple-choice questions. Get **1 minute of playtime per correct answer**!
- **Play Bank**: Earned minutes saved in browser (localStorage). Use them for play sessions.
- **Reward Games** (playtime motivator):
  - Tic Tac Toe (vs Computer)
  - Classic Snake (Google Snake style)
  - Sea Battle (simplified Battleship)
- **Progress Tracking**: Total correct answers, quizzes completed, earned minutes, simple badges.
- **Kid-Friendly Design**: Bright colors, large buttons, emojis, instant feedback, confetti celebrations, encouraging messages. Big touch-friendly UI.

Kids who are ahead can challenge higher levels. Kids who need support can start at their level and practice concepts repeatedly.

## 🚀 How to Run the App (Local Python HTTP Server)

1. Make sure you are in the project folder:
   ```bash
   cd /home/workdir/artifacts
   ```

2. Start the local server (no install needed, Python 3 built-in):
   ```bash
   python -m http.server 8000
   ```

3. Open your browser and go to:
   ```
   http://localhost:8000/index.html
   ```

4. (Optional) To stop the server: Press `Ctrl + C` in the terminal.

**That's it!** The entire app (including all games, questions, and logic) is in `index.html`.

## 📁 Project Files
- `index.html` — The complete single-file web app (HTML + CSS + JS)
- `README.md` — This file (usage & overview)
- `claude.md` — Detailed spec + implementation notes for future fine-tuning / AI-assisted improvements (Claude, Cursor, etc.)

## 🎮 How Kids Use It (Typical Flow)
1. Open app → See cute welcome.
2. **Choose Level** (1/2/3) from big colorful cards.
3. In **Learn** tab → Pick **Math** or **Reading**.
4. Tap **Start Quiz** → Answer 5 fun questions.
5. Get instant feedback + **+1 min per correct** added to Play Bank automatically!
6. Go to **Play** tab → See your earned minutes.
7. (Optional) Start a timed **Play Session** (deducts from bank).
8. Click any game card → Play in a popup modal!
9. Check **Progress** tab for stats & achievements.
10. Repeat to earn more time & improve skills. Perfect for short daily sessions.

## 💡 Educational Goals
- Reinforce or advance grade-level concepts in Math (counting, arithmetic, patterns, intro multiplication/fractions) and Reading (vocab, comprehension, grammar basics).
- Build confidence with immediate positive feedback.
- Gamification motivates without pressure (no failing — just earn more by trying).
- Self-paced: Advanced kids jump levels; struggling kids repeat Level 1 quizzes.

## 🛠️ Technical Notes
- **Single file**: Everything self-contained. Easy to share or host anywhere static (GitHub Pages, etc.).
- **Persistence**: Uses `localStorage` — progress survives page refresh / browser close.
- **No backend**: 100% client-side.
- **Accessibility**: Large text, high contrast, keyboard friendly (games use arrows + clicks).
- **Mobile/Tablet ready**: Responsive grid & big tap targets (best on tablet for kids).
- **Reset**: In Progress screen there's a "Reset All Progress" button (for parents/testing).

## 📝 Future Ideas (for fine-tuning)
See `claude.md` for detailed prompt-ready notes, current limitations, and prioritized enhancements (more questions, better AI opponents, animations, accessibility polish, parent dashboard, etc.).

Made with ❤️ for young learners. Have fun learning & playing!

---
*Command to serve: `python -m http.server 8000` (from artifacts folder)*
