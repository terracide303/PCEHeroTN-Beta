# AI disclosure

I want to be fully transparent about how PCEHeroTN is made.

## These are ports

I did not invent any of this. PCEHeroTN takes work that other people made and brings it to one more platform, the Tang Nano 20K:

- the PC Engine core is Gregory Estrade's (Torlus) FPGAPCE, with the CPU, sound chip and clock logic of the MiSTer TurboGrafx16 core (Sorgelig, srg320, greyrogue, Kitrinx, dshadoff) and the video chips of the MiST TurboGrafx16 core
- the SDRAM controller comes from Till Harbaum and Mateusz Nalewajski (NanoMig); Alastair M. Robinson's PC Engine work and write-ups showed how to feed the PC Engine from SDRAM
- the framework, the menu, the SD card and USB link and the Pico firmware come from Till Harbaum and the MiSTle-Dev family (FPGA-Companion, MiSTeryNano)
- the SD card reader is WangXuan95's (with writing added by lfantoniosi) and the HDMI video and sound is Sameer Puri's
- the PC Engine and its games belong to NEC, Hudson Soft and the game makers

I stand on the shoulders of giants, and all the credit goes to them. The full list is in [CREDITS.md](CREDITS.md). If I have forgotten someone, tell me and I will add them.

## I use Claude

I use Claude (Anthropic's AI, through Claude Code) wherever I can, because it lets me bring more cores to this platform than I could on my own. Claude wrote most of the code, the changes to the Pico firmware and these pages. By my honest estimate that is roughly 80% of the work. What I do:

- decide what to build, and in what order
- run every build on real hardware (the Tang Nano 20K)
- test everything I am able to test, and say what I could not
- correct what is wrong and make the small changes myself

## How well it is tested

I do this as well and as honestly as I can. The Known issues list in the [README](README.md) says what is not working or not tested, and [CHANGES.md](CHANGES.md) says what changed. I do not claim anything that I have not seen working. AI-written code can contain mistakes that I did not notice. If you find one, please open an issue.

## The commits are the record

The recent commits in this repository, from Release Candidate 2 on (5 October 2026), carry a `Co-Authored-By: Claude` line. The first ten commits, from the time of Release Candidate 1 (29 September to 1 October 2026), do not. `git log` therefore shows how much Claude did in the recent work, and which changes are mine alone. I would rather you can check it than take my word for it.

## If you do not want AI-assisted work

That is fair. You do not have to use it. The licences are in the `licenses` folder, and the source of the release is in the zip, so you can read exactly what it is.
