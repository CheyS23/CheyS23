## Hi, I'm Chey

I design and build software for reading and analysing legislation, alongside an audio-led running game for iPhone. I lead the design of each project and develop it with Claude Code. Both are projects in progress: working prototypes you can try now, still being built.

## Demos

Both projects are in progress. What is built so far runs in a browser, with nothing to install.

| Project | Start here | Also |
| --- | --- | --- |
| **Parallax**: finds where Indian laws overlap and conflict | **[Three-minute tour](https://cheys23.github.io/Parallax/#tour)** | [Live site](https://cheys23.github.io/Parallax/) · [Seven documented conflicts](https://cheys23.github.io/Parallax/#cases) · [Code](https://github.com/CheyS23/Parallax) |
| **Tenacity**: a running game for iPhone | **[Two-minute video](https://cheys23.github.io/Tenacity/demo/tenacity-demo.mp4)** | [Playable web demo](https://cheys23.github.io/Tenacity/) · [Stories](https://github.com/CheyS23/Tenacity/tree/main/plots) · [Code](https://github.com/CheyS23/Tenacity) |

## Legal technology

### Parallax

**[Take the three-minute tour](https://cheys23.github.io/Parallax/#tour)** · **[Open the live site](https://cheys23.github.io/Parallax/)** · **[See the code](https://github.com/CheyS23/Parallax)**

Indian statutes repeat and contradict each other, and courts spend years deciding which one wins. Parallax reads one Act against a library of 79 and shows where provisions are duplicated, overlap, or set different terms for the same thing.

- **Find overlaps**: type the name of one Act and it is checked against every other text in the library, with the most overlapping ranked first. [The Code on Wages](https://cheys23.github.io/Parallax/#compare~code-on-wages-2019~all) brings up the other three labour codes.
- **Documented conflicts**: [seven real cases](https://cheys23.github.io/Parallax/#cases) where two or more Acts collided and a court had to choose, each linked to the provisions on both sides.

- **Library**: 79 Acts and sets of rules, found by State, by area of law (family, commercial, insurance, property, labour, criminal and more) or by typing a name. Each text is laid out section by section, with full-text search across the library.
- **Compare**: pick two Acts and see matching provisions side by side, labelled near-duplicate, substantial overlap or related, with shared wording highlighted. [Hindu Marriage Act against Special Marriage Act](https://cheys23.github.io/Parallax/#compare~hindu-marriage-act-1955~special-marriage-act-1954) finds 19 near-duplicate provisions.
- **Possible conflicts**: clauses that say nearly the same thing but differ in a figure, a time limit, shall or may, and provisions on the same subject that set a different time limit, fine or prison term however they are worded. [Code on Wages against Code on Social Security](https://cheys23.github.io/Parallax/#compare~code-on-wages-2019~social-security-code-2020) shows a three-year limit in one and two years in the other.
- **Paste or upload**: compare any two texts that are not in the library, as `.txt`, `.pdf` or `.docx`. Nothing leaves your browser.

| Part | With |
| --- | --- |
| Site | Plain HTML, CSS and JavaScript on GitHub Pages, no build step |
| Scoring | TF-IDF cosine similarity over words and over legal concepts, shared three-word phrases, and clause-level checks for conflicts |
| Texts | Python scripts that import section-level text from India Code and other official sources |

The scores measure wording and stated terms, not law: they find candidates for review. The library is a selection, not the whole statute book, and the text has not been checked against later amendments.

**Status:** in progress, with a working site. Next: State Acts, the Acts the labour codes replaced, and a lawyer's review of a sample of flagged pairs.

## Game design and development

<a href="https://cheys23.github.io/Tenacity/"><img src="https://cheys23.github.io/Tenacity/tenacity-card.png" alt="Tenacity: a running game for iPhone. A commentator calls your run live while something chases you." width="100%"></a>

### Tenacity

**[Tenacity](https://github.com/CheyS23/Tenacity)** is a running game for iPhone. You pick a mission, put your headphones in, and a commentator calls your run live while something chases you. Slow down and the chaser closes in. Every few minutes a siren goes, and you have 20 seconds to sprint.

**[Play the web demo](https://cheys23.github.io/Tenacity/)** · **[Watch the 2-minute video](https://cheys23.github.io/Tenacity/demo/tenacity-demo.mp4)** · **[See the code](https://github.com/CheyS23/Tenacity)** · **[Read the stories](https://github.com/CheyS23/Tenacity/tree/main/plots)**

#### What's in it

- **Three missions**: Dead City (zombies), The Landing (aliens) and Station Zero (a failing space station). Each has its own commentator and a story told differently by day and by night.
- **A game that follows how you move**: an adaptive pace baseline, the chaser's gap, loot with a multiplier, 20-second sprints with a spoken countdown, power-ups, and a grade from S to C.
- **Sound in order**: the siren, then the zombies, then the call. The commentator never talks over a sound effect.
- **Voices**: the phone's voice shaped line by line, optional ElevenLabs voices with your own key, or the lines recorded in your own voice.
- **Also**: the real weather where you run, a daily streak, invite links, and kilometres or miles.

#### How it's built

| Part | With |
| --- | --- |
| iPhone app | Swift and SwiftUI, iOS 17 |
| Sound and voice | AVFoundation: speech, generated music and effects, recorded takes, pausing and resuming your own music |
| Web demo | The game's rules ported to plain JavaScript, with the Web Speech API, on GitHub Pages |
| Weather | Open-Meteo, no key needed |

I design the game and direct its stories and sound.

**Status:** in progress. A working prototype, tested in the iOS Simulator. Next: a real outdoor run on a phone, final voices and composed music.
