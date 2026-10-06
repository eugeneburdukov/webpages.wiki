How to convert to .mp4?

```bash
ffmpeg -i aw2_1.mov -vf scale=1920:1080 -c:v libx264 -b:v 14M -preset slow -c:a aac -b:a 128k -movflags +faststart aw2_1_1080p_web.mp4
```

```bash
ffmpeg -i LegoBatman_Legacy_of_the_Dark_Knight_2.mov -vf scale=1920:1080 -c:v libx264 -crf 23 -preset slow -c:a aac -b:a 128k -movflags +faststart LegoBatman_Legacy_of_the_Dark_Knight_2.mp4
```

How to convert to .mp4 preview?

```bash
ffmpeg -i aw2_1.mp4 -t 5 -vf "scale=1280:720,fps=30" -c:v libx264 -crf 26 -preset slow -c:a aac -b:a 128k -movflags +faststart aw2_1_preview.mp4
```

How to make a .gif?

```bash
ffmpeg -t 15 -i astrobot_1.mov -vf "fps=10,scale=100:-1:flags=lanczos,split[s0][s1];[s0]palettegen=max_colors=32:stats_mode=diff[p];[s1][p]paletteuse=dither=none" astrobot_1_100px.gif
```

One-line - just replace **007_First_Light_1.mov**
```bash
f="007_First_Light_1.mov"; b="${f%.*}"; ffmpeg -i "$f" -vf scale=1920:1080 -c:v libx264 -crf 23 -preset slow -c:a aac -b:a 128k -movflags +faststart "$b.mp4" && ffmpeg -i "$b.mp4" -t 5 -vf "scale=1280:720,fps=30" -c:v libx264 -crf 26 -preset slow -c:a aac -b:a 128k -movflags +faststart "${b}_preview.mp4" && ffmpeg -t 15 -i "$b.mp4" -vf "fps=10,scale=100:-1:flags=lanczos,split[s0][s1];[s0]palettegen=max_colors=32:stats_mode=diff[p];[s1][p]paletteuse=dither=none" "${b}_100px.gif"
```