# HSK 1 Exam Studio

Real-life **HSK 1 Computer-Based Mock Test (CBT)** simulator with 719+ non-repeating questions, audio-only Listening (2× replay limit, multi-speaker Mandarin TTS & speed control), Official 40Q Blueprint Mode, Dark Mode, Hanzi Writing Pad, Flashcards, Streak tracker, Score Trend & Lesson Mastery Heatmap, and JSON/Mistake export.

## Host Free on GitHub Pages (2 Minutes)

1. Create a new **Public** repository on GitHub (e.g. `hsk1-exam-studio`).
2. Upload **`index.html`**, **`.nojekyll`**, and **`README.md`** into the root of the repository (Commit directly to `main`).
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
6. Wait ~30–60 seconds — your live site URL will appear at the top (`https://<your-username>.github.io/hsk1-exam-studio/`).

## Notes
- Works completely client-side (no backend or API keys required).
- Progress is saved automatically in the browser via `localStorage` and can be backed up/restored using the Export/Import JSON buttons in the header.
- Uses public CDN assets (Tailwind CSS, Chart.js, Lucide Icons, Canvas Confetti) and your browser's built-in `zh-CN` Mandarin speech synthesis voice for Listening audio.
