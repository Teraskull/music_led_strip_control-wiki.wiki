If your LED Strip does not react to music or only react if the music is very loud, you should increase the volume level of the microphone.

Open the volume mixer with:
`alsamixer -c 1`

Press F5 to show all Items. Increase the level of "Mic" and "Capture".
The mlsc programm can run in the background.

You can check the quality of the mic by using the record function
`arecord --device=hw:1,0 --format S16_LE --rate 44100 -c1 test.wav -V mono`

This will record an audio file, that you can play back with `aplay --device=plughw:1,0 test.wav`.

