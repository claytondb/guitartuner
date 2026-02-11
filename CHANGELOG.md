# Changelog

All notable changes to Guitar Tuner.

## [1.1.0] - 2025-02-10

### Added
- CHANGELOG.md to track project changes
- Verified microphone input and pitch detection

### Features Working
- Real-time chromatic tuning via microphone
- Pitch detection using autocorrelation algorithm
- Note display with octave number
- Cents meter showing flat/sharp deviation
- Visual "in tune" feedback (green glow, checkmark)
- Reference tone playback (click note to hear pitch)
- Instrument presets: Guitar, Bass, Ukulele, Violin
- Start/Stop tuner control

### Instrument Presets
- **Guitar**: E2, A2, D3, G3, B3, E4
- **Bass**: E1, A1, D2, G2
- **Ukulele**: G4, C4, E4, A4
- **Violin**: G3, D4, A4, E5

### Technical Notes
- Autocorrelation-based pitch detection
- FFT size: 4096 for accuracy
- No audio recorded or sent anywhere
- Pure JavaScript, no dependencies

## [1.0.0] - 2025-02-03

### Initial Release
- Chromatic guitar tuner
- Microphone-based pitch detection
- Multiple instrument presets
- Reference tone playback
