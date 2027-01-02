README_PLUG_NEW_MODULE.md

Plugging a New Module into Veda Play

Veda Play (vedacues.dev) is completely data-driven. Passing ?deck=<DECK>&valli=<SLUG>&stage=1 to play.html automatically fetches <DECK>_curriculum.md and renders all games tagged with <SLUG>.

Step 1: Add Curriculum Data (<DECK>_curriculum.md)

• New Collection (e.g., suktam): Create suktam_curriculum.md in the root directory.
• New Sub-Module (e.g., camakam inside rudram): Append directly to rudram_curriculum.md.
Format each game block using this exact pipe-delimited schema:
markdown
---

## <slug> | <index>/<total> | <Doorway Title> | <word-search | match | connections> | <Easy | Medium | Hard>
Ref: <Source or Anuvāka reference>
Hook: <1–2 sentence intro for the mini-lesson drawer>
- <Sanskrit> | <English> | <Root (verbs/tricky words only)> | <Sanskrit Verse> | <English Gloss>
Use code with caution.

Quick Curriculum Rules

• Keep Doorway Titles short (2–4 words) so they wrap cleanly in the two-line header.
• Use word-search for individual words and match for phrases or paired opposites.
• Leave column 3 (<Root>) blank (| |) unless the word is a verb or tricky vocabulary.

Step 2: Register the Slug in play.html

Open play.html and add <slug> with its Devanāgarī title and total game count to VALLI_META:
javascript
const VALLI_META = {
  siksha:      { sa: "शीक्षावल्ली",      total: 17 },
  brahmananda: { sa: "ब्रह्मानन्दवल्ली",  total: 11 },
  bhrugu:      { sa: "भृगुवल्ली",       total: 5  },
  namakam:     { sa: "रुद्रनमकम्",      total: 13 },
  camakam:     { sa: "चमकम्",          total: 11 } // ← Add new slug here
};
Use code with caution.
(Note: ANUVAAKA is optional and only used for external Upaniṣad reference links.)

Step 3: Add the Deck Card in index.html

Add a .deck-card pointing to play.html?deck=<DECK>&valli=<SLUG>&stage=1 using the matching color stripe class (upanishad, rudram, suktam-m, or suktam-f):
html
<div class="deck-card rudram">
  <div>
    <div class="valli-head"><span class="valli-sa">चमकम्</span><span class="valli-count">· 11 Games</span></div>
    <div class="valli-desc">Rhythmic prayers for vitality, harvest, and abundance.</div>
  </div>
  <a class="play-btn" href="play.html?deck=rudram&valli=camakam&stage=1">Play →</a>
</div>
Use code with caution.

Step 4: Deploy & Verify

1. Commit and push <DECK>_curriculum.md, play.html, and index.html to GitHub (Cloudflare Pages deploys automatically).
2. Open vedacues.dev/?v=999 if your browser holds onto a cached version of index.html.
