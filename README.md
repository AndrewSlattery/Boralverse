# Boralverse

An alternate-history worldbuilding and constructed-language repository centred on **Borland** (*Istr Boral*) — a surviving North Sea island roughly where Doggerland lay — and **Borlish** (*Borallesc*), the Insular Romance language spoken there, alongside related in-world languages (**Merch** and **Cambresc**).

For lore, linguistic overview, and AI collaborator onboarding, see [`CONTEXT.md`](CONTEXT.md).

---

## Directory Layout

The repository is organised into four top-level domains:

```text
Boralverse/
├── README.md                                # This layout guide
├── CONTEXT.md                               # Project lore, linguistics & AI collaborator guide
├── .gitignore                               # Ignores LaTeX intermediates, Lexique Pro caches/idx, workspace noise
│
├── Vault/                                   # Obsidian worldbuilding & grammar encyclopaedia (268 notes)
│   ├── .obsidian/                           # Vault settings, themes, hotkeys, Obsidian Publish config
│   ├── - Images/                            # Maps, flags, diagrams
│   ├── Boralverse Setting Overview.md       # Master introduction to the setting and Borlish
│   ├── Compendium.base                      # Obsidian Bases tables (Timeline, People, Places, Works, etc.)
│   ├── Almanac/                             # Calendar and festivals
│   ├── Art and Music/                       # Visual arts, sculpture, and music
│   ├── Events/                              # Historical events, Periods/, and War/
│   ├── Ideologies/                          # Social, political, and philosophical movements
│   ├── Individuals/                         # Nobles and Rulers/, Scholars and Scientists/, Writers/
│   ├── Mapbook/                             # Geography: Atlantic, Ceteromund/, Novomund/, Vetomund/
│   ├── Mythology/                           # Folklore and myth
│   ├── Objects/                             # Notable artefacts and objects
│   ├── Organisations/                       # Universities, leagues, religious orders, publishers
│   ├── Technology and Theory/               # Technology, science, and Substances/
│   ├── Tongues/                             # In-world language articles (Borlish/, Merch, Italian, Russian)
│   └── Works of Writing/                    # Works index, non-fiction, Fiction/, Genres/, Scitations/
│
├── Languages/                               # Constructed-language grammars, lexicons, and relays
│   ├── Borlish/
│   │   ├── Reference Grammar/               # XeLaTeX reference grammar (b-rg.tex, b-rg.pdf, chapters/, planning/)
│   │   ├── Lexicon/                         # SIL Lexique Pro dictionary (Borlish.db, Borlish.lpConfig, import map)
│   │   └── Vocabulary/                      # Active coining scratchpad (borlish words.txt) & WordFrequency 5000.txt
│   ├── Merch/
│   │   └── Lexicon/                         # SIL Lexique Pro dictionary for Merch (Merch.db, Merch.lpConfig)
│   └── Cambresc/                            # Cambrick (Boralverse Welsh) conlang relay materials
│       ├── Branching Relay/                 # 5-language relay (Cambresc -> Waľavaľwa/Middle Chiñ, Osroene/Alál)
│       └── Nexus Relay/                     # Umofa -> Cambresc relay
│
├── Corpus/                                  # Canonical blog/post corpus, structured facts & generated splits
│   ├── Scaunç.txt                           # Master Borlish post compilation (posts 1–251 + daily notes)
│   ├── borlish sentences with translations.txt  # Parallel Borlish–English sentence corpus
│   ├── all_claims_final.yaml                # Consolidated Phase-2 canon claims database (2,595 claims)
│   ├── scripts/
│   │   └── update_output_directory.py       # Splits Corpus/Scaunç.txt into Corpus/output_directory/
│   ├── output_directory/                    # Generated per-entry files (dictionary/, excerpt/, notes/, manifest.tsv, summary.txt)
│   └── archive/
│       └── pre-2022 notes.txt               # Frozen pre-2022 draft archive (retained for early footnotes/glosses)
│
└── Workbench/                               # Work-in-progress drafts, planning & research dossiers
    ├── drafts.txt                           # Active drafts for upcoming entries
    ├── lexember 2026 plans.txt              # Lexember 2026 prompts and blog-entry plan
    └── Notes/                               # Research dossiers and canon surveys
        ├── Atlantic Africa.md
        ├── Italy, Middlesea, Single Caliphate and Ireland.md
        ├── Tech Research.md
        └── World Map - 2026 Canon Survey.md
```

---

## Working with External Tools

### Obsidian (`Vault/`)
- Open `Vault/` directly as your Obsidian vault (**Open folder as vault** -> select `Vault`).
- Your `.obsidian/` configuration — including `publish.json` (Obsidian Publish site ID), custom themes (`Emerald`, `Wasp`), hotkeys, property types, and `Compendium.base` — was preserved intact.
- `Vault/.obsidian/workspace.json` is now gitignored so browsing notes does not create noisy diffs.
- Note that all vault links use Obsidian wikilink basenames (`[[Note Name]]`), so links stay intact regardless of subfolders.

### SIL Lexique Pro (`Languages/*/Lexicon/`)
- Open `Languages/Borlish/Lexicon/Borlish.db` for Borlish or `Languages/Merch/Lexicon/Merch.db` for Merch.
- Generated cache, backup, and index files (`*.lpConfig.bak`, `*.lpCache-*`, `*.idx`) are gitignored; Lexique Pro rebuilds `.idx` and `.lpCache-*` automatically when you open a `.db` file.

### Borlish Reference Grammar (`Languages/Borlish/Reference Grammar/`)
- Main source file: `Languages/Borlish/Reference Grammar/b-rg.tex` (requires **XeLaTeX** and the **Charis SIL** font; run twice for glossaries/TOC).
- Compiled deliverable: `b-rg.pdf` (kept in git). Intermediate LaTeX files (`*.aux`, `*.log`, `*.toc`, `*.synctex.gz`, etc.) are gitignored.

### Regenerating `Corpus/output_directory/`
`Corpus/output_directory/` is derived from `Corpus/Scaunç.txt` and should be regenerated rather than hand-edited after changes to `Scaunç.txt`:

```bash
python Corpus/scripts/update_output_directory.py
```

---

## Conventions & Where to Put New Files

| What you're adding | Where it goes |
|---|---|
| Encyclopaedia article (place, person, event, work, language note) | Matching category under `Vault/` (with YAML frontmatter matching `Vault/Compendium.base`) |
| Vault map, ensign, or diagram | `Vault/- Images/` (embedded as `![[filename.png]]`) |
| Borlish grammar chapters or elicitation planning | `Languages/Borlish/Reference Grammar/` |
| Dictionary entries (Borlish or Merch) | `Languages/Borlish/Lexicon/Borlish.db` or `Languages/Merch/Lexicon/Merch.db` |
| Uncoined word ideas or frequency lists | `Languages/Borlish/Vocabulary/` |
| Published / numbered blog posts & daily notes | `Corpus/Scaunç.txt` (then rerun `Corpus/scripts/update_output_directory.py`) |
| Work-in-progress drafts, Lexember plans, research dossiers | `Workbench/` or `Workbench/Notes/` |

**Do not hand-edit:**
- `Corpus/output_directory/*` — regenerated from `Corpus/Scaunç.txt`.
- `Corpus/archive/pre-2022 notes.txt` — frozen historical snapshot preserved for early footnotes (e.g. Caddisow, Bamackon) that later drafts omit.

---

## Migration Reference (Old -> New Paths)

| Previous path | New path |
|---|---|
| `Borlish/Obsidian/Boralverse/` | `Vault/` |
| `Borlish/Obsidian/.obsidian/`, `Borlish/Obsidian/.claude/` | Removed (obsolete nested vault & duplicate settings) |
| `Borlish/Borlish - Reference Grammar/` | `Languages/Borlish/Reference Grammar/` (build intermediates removed) |
| `Borlish/Lexique Pro/Data/Borlish.*` | `Languages/Borlish/Lexicon/` (`.bak`/`.lpCache`/`.idx` removed) |
| `Borlish/Lexique Pro/Data/Merch/` | `Languages/Merch/Lexicon/` (`.bak`/`.lpCache`/`.idx` removed) |
| `borlish words.txt`, `Borlish/WordFrequency 5000.txt` | `Languages/Borlish/Vocabulary/` |
| `Borlish/BV - *.txt` (3 legacy plain-text overviews) | Retired (canonical versions live in `Vault/`) |
| `Cambresc/*.txt` (20 relay files) | `Languages/Cambresc/Branching Relay/` |
| `Cambresc/Nexus Relay/` | `Languages/Cambresc/Nexus Relay/` |
| `Scaunç.txt`, `borlish sentences with translations.txt`, `all_claims_final.yaml` | `Corpus/` |
| `Data/update_output_directory.py` | `Corpus/scripts/update_output_directory.py` |
| `Data/output_directory/` | `Corpus/output_directory/` |
| `Data/pre-2022 notes.txt` | `Corpus/archive/pre-2022 notes.txt` |
| `drafts.txt`, `lexember 2026 plans.txt` | `Workbench/` |
| `notes - *.md` (4 research files) | `Workbench/Notes/` |
