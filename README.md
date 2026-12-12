# Tone Sphere v0.1.0
音の変化を、目で見る。

## Development roadmap
13 meetings, 892 adopted specification entries (including overlaps; not implemented feature count).

| Meeting | Scope | Entries |
|---|---|---:|
|1|Basic direction|4|
|2|Visualization engine|28|
|3|Distortion|30|
|4|Spatial effects|40|
|5|Modulation|50|
|6|Dynamics|50|
|7|Filter/EQ|60|
|8|Pitch/special|60|
|9|Amp/cabinet|80|
|10|Sources/playback|100|
|11|Analysis|120|
|12|3D rendering|150|
|13|Effect chains|120|

## v0.1.0
Web Audio API oscillator, seven simplified effect models, five serial stages, stage selection, Canvas pseudo-3D sphere, waveform, FFT and RMS. No actual WebGL, instrument samples, hardware models, parallel routing or live instrument input yet. Full item-level specification register remains to be imported.

## Manual test 001 (all unverified)
- [ ] Page loads
- [ ] Play/stop
- [ ] Four oscillator types
- [ ] Frequency and volume
- [ ] Dry/wet audition
- [ ] Sphere response
- [ ] Waveform response
- [ ] FFT response
- [ ] Add/remove effects
- [ ] Reorder effects
- [ ] Toggle and strength
- [ ] Stage selection

## Deployment
GitHub Settings > Pages > Deploy from a branch > main > / (root). Save. Deployment and browser tests not yet verified.
