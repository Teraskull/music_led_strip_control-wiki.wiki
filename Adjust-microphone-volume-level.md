If your LED Strip does not react to music or only reacts if the music is very loud, you should increase the volume level of the microphone.

Open the volume mixer:
```shell
alsamixer -c 1
```

Press F5 to show all items. Increase the level of "Mic" and "Capture".
MLSC can run in the background.

You can check the quality of the mic by using the record function:
```shell
arecord --device=hw:1,0 --format S16_LE --rate 44100 -c1 test.wav -V mono
```

This will record an audio file that you can play back:
```shell
aplay --device=plughw:1,0 test.wav
```

If your LED Strip flickers on music modes while no music is playing, adjust the **Minimum Volume Threshold** in **General Settings**:

![image](https://user-images.githubusercontent.com/24798198/113499374-de381000-9515-11eb-885d-c206010eb8b3.png)

Common values are 0.001 - 0.009.

Revision 2.2