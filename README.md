# Tinnitus Simulator

A single-page website that synthesizes one person's tinnitus as five layered tones,
using the Web Audio API. No audio files — everything is generated live in the browser,
so every parameter is adjustable in real time.

## The sound being reproduced

| Frequency | Waveform | Volume | Character | Ear |
|-----------|----------|--------|-----------|-----|
| 5272 Hz | sawtooth | 25% | very faint | left |
| 3503 Hz | sine | 83% | high, constant, fuzzy | left |
| 2858 Hz | square | 78% | beeping, somewhat periodic | right |
| 111 Hz | sine | 48% | low hum | right |
| 106 Hz | square | 48% | constant | right |

The two highest tones are panned to the **left ear** per the description; the rest to the right.
Every tone has its own Pan slider so this can be changed.

### "Somewhat periodic" beeping

The 2858 Hz square beeps on/off. Three controls shape it:

- **Beep period** — base length of one on+off cycle.
- **Duty** — fraction of the cycle the tone is on.
- **Irregularity** — random jitter added to each on/off interval. `0%` = perfectly
  metronomic; higher = more erratic. The default (`45%`) gives the "somewhat periodic" feel.

### "Fuzzy"

Toggling *fuzzy* adds a slightly detuned twin oscillator. The two beat against each other,
producing the rough, fuzzy texture described for the 3503 Hz tone.

## Running it

It's a static file. Just open `index.html`, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploying to GitHub Pages

1. Create a repo and push these files.
2. Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch `main`, folder `/ (root)`.
3. The site goes live at `https://<user>.github.io/<repo>/`.

## Safety

These are loud, sustained pure tones. Start with the master volume low, especially on
headphones.
