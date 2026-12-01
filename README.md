![Music Mood Visualizer](banner.svg)

# Music Mood Visualizer

Watch sound bloom into light while you log how the music feels, including the moments it gives you chills.

[Try it live](https://koushiki1122.github.io/music-mood-visualizer/)

## How to use

1. Pick a source: **Load audio file**, **Microphone** or **Demo loop**.
2. Click the mood grid to log a moment. Horizontal is unpleasant to pleasant, vertical is calm to excited.
3. Press **Chills** (or **C**) when the music gives you chills.

The scene tints to the mood you last logged. Loudness, brightness, bass and an estimated tempo are logged with every entry.

## Data you can download

Every rating is saved to a CSV on your own device with these columns:

```
type,time_s,valence,arousal,loudness,brightness_hz,bass,bpm_est,track
```

`type` is `affect` or `chills`. Valence and arousal range from -1 to 1.

## Privacy

Audio files and microphone input are analysed in your browser and never uploaded. Nothing is uploaded to a server of mine.

## Built with

Canvas 2D, Web Audio. A single `index.html`, no build step. To run it locally, open the file in a browser, or serve the folder with `python3 -m http.server` (the camera and sensors need `localhost` or HTTPS).

## Note

This is a learning tool and a demonstration, not a validated research instrument.

By [Koushiki Roy](https://github.com/KOUSHIKI1122)
