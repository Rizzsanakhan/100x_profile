# Rizwan Sanakhan portfolio

Static site. No build step.

```
index.html
media/
  manchanabele-dam.mp4   <- your video (add this)
  poster.jpg             <- optional still frame shown before the video loads
```

## 1. Prepare the video (short, small, no audio)

```
ffmpeg -i input.mp4 -t 15 -vf "scale=1280:-2,fps=30" -an -c:v libx264 -crf 28 -preset slow -pix_fmt yuv420p -movflags +faststart media/manchanabele-dam.mp4
ffmpeg -i media/manchanabele-dam.mp4 -frames:v 1 -q:v 4 media/poster.jpg
```

Aim for 10-15 seconds and under 8 MB so it starts quickly on a phone. GitHub blocks files over 100 MB.

## 2. Host free on GitHub Pages

1. Create a public repository, for example `rizz-portfolio`.
2. Upload `index.html` and the `media` folder to the repository root.
3. Go to Settings > Pages. Under Build and deployment choose "Deploy from a branch", branch `main`, folder `/ (root)`, then Save.
4. After a minute the site is live at `https://<your-username>.github.io/rizz-portfolio/`.
5. Open the link in a private window and on your phone to check it.

Before you publish drone footage of a government dam, confirm you have your department's permission.
