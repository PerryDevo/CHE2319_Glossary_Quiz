# CHE2319 Glossary Quiz

A self-contained revision quiz on the 118 terms in the CHE2319 Pharmaceutical Chemistry weekly glossaries (Weeks 1–12). Students choose a topic, a question type and a length, answer multiple-choice questions, see the full definition after each answer, and can retry the terms they missed.

- **One file:** everything (page, styles, script and glossary) is in `index.html`.
- **No accounts, installs or tracking:** it runs in any modern browser on a phone, tablet or computer.
- **Works offline:** it loads nothing from the internet. The only thing stored is each student's best score, in their own browser.
- **Open source:** MIT Licence (see `LICENSE`).

## Put it online

Any static web host works, because the site is a single HTML file. Three options:

1. **GitHub Pages (free, permanent link)**
   1. Create a public repository on GitHub, e.g. `che2319-glossary-quiz`.
   2. Upload `index.html`, `README.md` and `LICENSE`.
   3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and save.
   4. After a minute the quiz is live at `https://<your-username>.github.io/che2319-glossary-quiz/`.
2. **Netlify Drop (free, no Git):** drag the folder onto https://app.netlify.com/drop. Sign up to keep the link permanently.
3. **University web space:** upload `index.html` to any web space that serves HTML pages. Many VLEs download HTML files rather than display them, so test the link on a phone first.

Then make a QR code for the live link (most QR generators work), and replace the QR code on slide 6 of the viva preparation deck.

## Edit the questions

Open `index.html` in a text editor and find the block between `GLOSSARY` and `end of glossary`. Each line is one term:

```js
["Binding site", "The region of a protein where a ligand binds.", 2],
```

- Add, remove or change lines, keeping the quotation marks, commas and square brackets.
- The number is the week. Weeks 1–3, 4–6, 7–9 and 10–12 form the four topic groups in the quiz menu.
- Wrong answers are picked automatically from the same topic group. To stop two near-synonyms being offered as wrong answers for each other, add them to the `SAME` list just below the glossary.

## Accessibility

Answers can be chosen by tapping or with the keyboard (keys 1–4, then Enter for the next question). The page follows the device's light or dark setting and respects reduced-motion settings.
