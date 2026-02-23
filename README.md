# Guitar Tuner

A free online chromatic tuner for guitar, bass, ukulele, and any other instrument.

## Features

- **Microphone-Based** - Uses Web Audio API to analyze pitch
- **Chromatic Tuning** - Works with any instrument, any note
- **Visual Feedback** - Clear display showing current note and how far off you are
- **No Installation** - Pure HTML/CSS/JS, runs in any modern browser

## How to Use

1. Open `index.html` in a web browser
2. Click to allow microphone access
3. Play a note on your instrument
4. The tuner shows:
   - Detected note (A, B, C, etc.)
   - Cents sharp or flat
   - Visual indicator for tuning direction

## Standard Guitar Tuning

| String | Note | Frequency |
|--------|------|----------|
| 6 (low) | E2 | 82.41 Hz |
| 5 | A2 | 110.00 Hz |
| 4 | D3 | 146.83 Hz |
| 3 | G3 | 196.00 Hz |
| 2 | B3 | 246.94 Hz |
| 1 (high) | E4 | 329.63 Hz |

## Tech

- Pure HTML/CSS/JavaScript (no dependencies)
- Web Audio API for pitch detection
- Responsive design for mobile use

## License

MIT
