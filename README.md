# Threnos Games

I make games and small tools, and I publish the measurements behind my claims, including the ones I had to correct.

I build with AI coding agents and local language models, then check the results with tests and measurements.

### Start here

**[seikilos-gpu-bench](https://github.com/threnosgames/seikilos-gpu-bench)** · Python<br>
Checks whether a GPU speed-up claim holds up. It recomputes the numbers, rejects impossible results and looks for a control group. 66 tests, no dependencies.

**[RTX 3090](https://github.com/threnosgames/phainou-rtx3090-unlock)** and **[RTX 3060](https://github.com/threnosgames/hoson-rtx3060-unlock)** lab notes<br>
Tensor unlock and undervolt results with raw logs. On the RTX 3090, the undervolt cut FurMark power by 30 W and temperature by about 5 °C, for about 2.5% fewer frames.

**[medz-legacy-toolkit](https://github.com/threnosgames/medz-legacy-toolkit)** · Python, Windows<br>
Prepares a music library for old iPods, with loudness analysis and headphone correction. It never writes to the device itself.

### A correction I am glad I made

I first reported a ×2.05–2.10 TF32 gain on the RTX 3060. The two runs had used different iteration counts, so I [withdrew the number](https://github.com/physicsdolphin/nv-uefi-unlocker/issues/238#issuecomment-6890508481). The audit tool warns about exactly this kind of mismatch.

### Games

**Bloomslide**, a mobile game, is in preparation. [Store images](https://github.com/threnosgames/bloomslide/tree/main/img/screenshots-tr)
