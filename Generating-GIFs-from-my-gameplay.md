How to make a .gif?

```bash
ffmpeg -t 15 -i astrobot_1.mov -vf "fps=10,scale=100:-1:flags=lanczos,split[s0][s1];[s0]palettegen=max_colors=32:stats_mode=diff[p];[s1][p]paletteuse=dither=none" astrobot_1_50px.gif
```