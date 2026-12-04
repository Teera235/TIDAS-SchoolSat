<p align="center">
  <img src="docs/images/hero.png" alt="TIDAS: tsunami signals in the ionosphere, a detector built for a CubeSat payload" width="100%">
</p>

<p align="center">
  <img alt="GISTDA SchoolSat 3" src="https://img.shields.io/badge/GISTDA%20SchoolSat%203-winner-222222?style=flat-square">
  <img alt="Target MCU" src="https://img.shields.io/badge/MCU-STM32H753-222222?style=flat-square">
  <img alt="Model" src="https://img.shields.io/badge/model-11.7k%20params-222222?style=flat-square">
  <img alt="Firmware" src="https://img.shields.io/badge/firmware-ANSI%20C99-222222?style=flat-square">
</p>

<p align="center">
  <b>A tsunami detector small enough to fly: it reads GNSS signals passing through the ionosphere and runs on a CubeSat microcontroller.</b><br>
  TIDAS (Tsunami Ionospheric Detection and Alert Satellite), team TIDAS, Faculty of Engineering, KMUTT.
</p>

---

> This is a showcase repository: design, results and figures. The source code lives in a private working repository while the payload is being developed further.

## Why this exists

A tsunami pushes the air above the ocean, and that pressure wave travels up into the ionosphere. There it shows up as a Traveling Ionospheric Disturbance (TID): a small ripple in the electron content that GNSS signals pass through on their way to a receiver. Detecting those ripples is a way to see a tsunami from above, in places with no tide gauges or buoys.

Research tools for this already exist. The TIDD toolkit from NASA JPL, Sapienza University of Rome and UCLA detects TIDs with a ResNet34 image model. It works well, but it needs about 85 MB and a GPU. A 0.5U experiment payload on a 6U CubeSat has a microcontroller with 2 MB of flash and 1 MB of RAM.

TIDAS redesigns the detector to fit that budget, and is honest about what it costs in accuracy.

## How it works

![From dual frequency GNSS phase to dsTEC/dt, a CNN1D + LSTM, a probability and a thresholded alarm. Diagram by the author.](docs/images/pipeline.png)

1. **Measure.** Dual frequency GNSS carrier phase gives the change in slant electron content along each satellite pass (dsTEC/dt).
2. **Classify.** A compact CNN1D + LSTM reads the raw dsTEC/dt sequence directly, instead of converting it to images first as the original pipeline did.
3. **Score.** The model outputs a probability per window, not a hard label.
4. **Decide.** A pass is flagged only if the probability stays above a threshold for a run of consecutive windows. Both numbers can be changed in orbit by telecommand, without reflashing the model.
5. **Run on the payload.** The forward pass is reimplemented in dependency free ANSI C99 for an STM32H753 (Cortex-M7), with FreeRTOS handling GNSS acquisition, TEC computation and inference.

## Features

**Small enough to fly.**

![Parameter count of ResNet34 + GADF against the TIDAS CNN1D + LSTM, log scale. Diagram by the author.](docs/images/model_size.png)

About 11,698 parameters: roughly 46 KB in float32 or 27 KB in int8, against about 21 million parameters and 85 MB for the upstream ResNet34. That is about 1,800 times smaller.

**A tunable operating point.** Because the model outputs a probability, the alarm rule can be tuned after training. Reading the same network with hard argmax labels gives F1 = 42.5% and precision 48.1%. Thresholding the probability lifts that to F1 = 48.6% and precision 79.5%, for one extra `expf` per inference.

![False alarms and recall against the minimum run length at threshold 0.95. Diagram by the author.](docs/images/false_alarms.png)

The chart shows the trade that sets the operating point. Requiring a longer run of high probability windows cuts false alarms from 1,725 to 9 across 5,229 quiet passes, while recall falls from 0.78 to 0.35. The chosen point, threshold 0.95 with a run of 18, is the one with the best pass level F1. It sits at the quiet end of the curve: few false alarms, at the cost of missing many events.

**Firmware verified against the reference.** The C implementation reproduces the trained PyTorch model on all 27 real verification windows. The largest probability difference is 0.012, explained by floating point summation order.

**Numbers that check themselves.** A script asserts that every headline number in the technical report matches its source JSON, so the write up cannot drift from the results.

## Results

Scored per satellite pass over all 5,329 held out passes (100 with a TID, 5,229 without), at the true class balance with no subsampling. Threshold 0.95, minimum run 18.

| Metric | Value |
|---|---|
| F1 | 48.6% |
| Precision | 79.5% |
| Recall | 35.0% |
| False alarms | 9 of 5,229 quiet passes (0.17%) |
| Upstream ResNet34, for reference | F1 91.7% under a narrower protocol, does not fit the MCU |

**Numbers we corrected.** Two earlier figures were too optimistic and should not be quoted:

| Earlier figure | What was wrong | Honest value |
|---|---|---|
| Per window F1 33.2%, precision 21.1% | test negatives had been thinned 20 times before the split | F1 6.7%, precision 3.6% |
| Sequence level F1 61.3% | only passes known to contain a TID were scored | pass level F1 48.6% over all passes |

A third problem, a split that leaked 80.3% of test passes from training, was caught before it reached the report and that run was discarded.

In the competition, the payload went through thermal testing at GISTDA Sriracha and recorded 55.78 hours of observations.

## Limitations and next steps

- The firmware has not yet been cross compiled and run on a physical STM32H753. Latency and RAM figures are host and analytical estimates.
- No GNSS receiver has yet been confirmed to expose the raw dual frequency carrier phase needed for dsTEC/dt in the field.
- Generalisation across events is weak: trained on Hawaii and tested on Chile, F1 is 1.6%. This is the main open research problem.
- Recall of 35% means about two thirds of real events are missed. Raising recall without bringing back false alarms is the top modelling priority.
- The probability output is used as a ranking score. Its calibration has not been measured yet.

The next step is developing the payload with GISTDA engineers toward a real flight unit.

## Credits

Team TIDAS, Faculty of Engineering, King Mongkut's University of Technology Thonburi. Winner of the 3rd GISTDA School Satellite Competition (2026). Teerathap Yaisungnoen worked on system design, signal processing, the onboard model and its embedded implementation.

Built on the TIDD toolkit and dataset by NASA JPL, Sapienza University of Rome and UCLA (Constantinou et al.), Apache License 2.0.

## License

Text and figures in this repository: CC BY 4.0. The upstream TIDD code remains under the Apache License 2.0.
