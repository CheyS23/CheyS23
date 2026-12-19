<a href="https://cheys23.github.io/Tenacity/"><img src="https://cheys23.github.io/Tenacity/tenacity-card.png" alt="Tenacity: a running game for iPhone. A commentator calls your run live while something chases you." width="100%"></a>

## Hi, I'm Chey

I'm building **[Tenacity](https://github.com/CheyS23/Tenacity)**, a running game for iPhone. You pick a mission, put your headphones in, and a commentator calls your run live while something chases you. Slow down and the chaser closes in. Every few minutes a siren goes, and you have 20 seconds to sprint.

**[Play the web demo](https://cheys23.github.io/Tenacity/)** · **[Watch the 2-minute video](https://cheys23.github.io/Tenacity/demo/tenacity-demo.mp4)** · **[See the code](https://github.com/CheyS23/Tenacity)** · **[Read the stories](https://github.com/CheyS23/Tenacity/tree/main/plots)**

### What's in it

- **Three missions**: Dead City (zombies), The Landing (aliens) and Station Zero (a failing space station). Each has its own commentator and a story told differently by day and by night.
- **A game that follows how you move**: an adaptive pace baseline, the chaser's gap, loot with a multiplier, 20-second sprints with a spoken countdown, power-ups, and a grade from S to C.
- **Sound in order**: the siren, then the zombies, then the call. The commentator never talks over a sound effect.
- **Voices**: the phone's voice shaped line by line, optional ElevenLabs voices with your own key, or the lines recorded in your own voice.
- **Also**: the real weather where you run, a daily streak, invite links, and kilometres or miles.

### How it's built

| Part | With |
| --- | --- |
| iPhone app | Swift and SwiftUI, iOS 17 |
| Sound and voice | AVFoundation: speech, generated music and effects, recorded takes, pausing and resuming your own music |
| Web demo | The game's rules ported to plain JavaScript, with the Web Speech API, on GitHub Pages |
| Weather | Open-Meteo, no key needed |

I design the game and direct its stories and sound, and I build it with Claude Code.

**Status:** a working prototype, tested in the iOS Simulator. Next: a real outdoor run on a phone, final voices and composed music.
