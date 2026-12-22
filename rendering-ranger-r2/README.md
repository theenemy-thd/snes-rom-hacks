# Rendering Ranger R2 (Japan) TREX

Apply `Rendering Ranger R2 (J) TREX.ips` to **Rendering Ranger R2 (Japan)**, CRC32 `8FB5AC86` (2 MiB, no header). The ROM stays 2 MiB. Patched ROM CRC32: `B71A6F79`.

## Screenshots

| Trainer menu | Name entry | Hall of Fame |
|:-:|:-:|:-:|
| <img src="screenshots/trainer.png" width="256"> | <img src="screenshots/score.png" width="256"> | <img src="screenshots/hiscore.png" width="256"> |

## High score table (made permanent)

Rendering Ranger R2 already has its own 10-entry **HALL OF FAME** (score, level reached and a 16-letter name), but the original keeps it only in RAM, so it is gone at power off. This patch **keeps the game's own Hall of Fame in battery SRAM**. The game's own screens are used unchanged:

- Names are entered on the game's own score screen after game over or the ending, and saved straight away.
- After a game the Hall of Fame shows for 6 s (any button leaves early), then the title.
- Left idle for 20 s, the title shows the Hall of Fame for 10 s with the title music still playing.
- VIEW HIGHSCORES in the options works as before.
- Nothing is saved while any trainer option is on (or SELECT LEVEL is not 1).

The game builds its random numbers from its own program code. The patch makes sure those numbers stay exactly the original's, so enemy behaviour is unchanged.

## FastROM and missed frames

**FastROM: added.** The original is SlowROM.

The original game never drops a frame: 8000 frames (2 min 13 s) of scripted play on each of the nine levels missed 0 frames before and 0 after. FastROM makes the loading quicker:

| | Before | After |
|---|---|---|
| Missed frames, each of the 9 levels | 0 | 0 |
| Power on to title (frames) | 732 | 722 |
| New game to play, level 1 (frames) | 676 | 652 |
| New game to play, level 5 (frames) | 713 | 686 |
| New game to play, level 9 (frames) | 677 | 655 |

## Trainer options

| Option | |
|---|---|
| UNTOUCHABLE | Enemies, shots, scenery and crushing blocks do no harm. Falling down a pit (level 1) still costs a life, so pair it with UNLIMITED LIVES. |
| UNLIMITED LIVES | Lives never go down; 1-ups still count. |
| UNLIMITED ENERGY | Hits take no energy. |
| UNLIMITED WEAPONS | The mega weapon stock never goes down. |
| SELECT LEVEL 1-9 | A new game starts at the chosen level. A password still starts its own level. |
