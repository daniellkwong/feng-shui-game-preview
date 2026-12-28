# Valley music

Original instrumental recording generated with OpenAI Sound on 2026-12-27
UTC for this game. No external samples, recordings or compositions were
supplied. Use of the generated audio is subject to the applicable OpenAI
terms. The game distributes only compressed derivatives.

The 114-second performance was divided into three 38-second movements in
order. `still.mp3` accompanies arranging, the builder and prototype floor
plans. `daily.mp3` and `infinite.mp3` accompany their respective modes,
including their floor plans. Original button, selection, submission and
optimal-layout effects are synthesized in src/audio/sound.ts using Web Audio
oscillators through the same master volume. No additional samples are used.

FFmpeg encoded the stereo MP3s at 44.1 kHz and 96 kbps with 14 dB of gain,
a 1.2-second fade in and a 2-second fade out to soften the loop boundaries.
The player fetches only requested tracks after a gesture. Keep the master
and Sound continuation file out of the public bundle.
