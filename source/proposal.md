---
title: "Telescope-Based Quadrant Detector System with Edge AI for Non-Invasive Monitoring of Flying Insects"
subtitle: "Project Proposal — PH 3039 Capstone Projects 2026/7, Project 1"
---

| | |
|---|---|
| **Project type** | Autonomous, low-power data acquisition system for long-range optical sensing (telescope set-up) |
| **Edge platform** | Arduino Nano 33 BLE Sense Rev2 (primary); Raspberry Pi Pico (alternative) |
| **Target application** | Outdoor, non-invasive remote monitoring of mosquitoes and other flying insects over open areas |
| **Team** | R. Ahkash (17210), D. Harishun (17223), Shiran Randunu (17273) |
| **Proposed duration** | Six weeks |
| **Date** | 27 November 2026 |

# Abstract

Monitoring flying insects such as mosquitoes is important for public health and agriculture, but traps are slow, labour-intensive and kill the insects they count. Entomological lidar and related optical sensors measure insects remotely as they fly through a light path. The flapping wings modulate the received light at the wing-beat frequency (WBF), which can be used to detect, size and classify insects (Kirkeby et al., 2016; Malmqvist et al., 2018; Kirkeby et al., 2021; Saha et al., 2023).

This project will design, build and test a **complete, self-running, low-power data acquisition (DAQ) system** built around a **quadrant photodiode (QPD)** at the focus of a small **refractor telescope**. Once switched on, the system acquires data by itself, with no operator. It either processes the data on the device and keeps only compact event records, or sends the recorded events to a computer for further processing. It runs from a battery and is designed to draw as little energy as possible. Four transimpedance amplifiers (TIAs) convert the quadrant photocurrents $I_1 \ldots I_4$ into voltages. A microcontroller samples them and computes two real-time data streams on the device. The first is the **sum signal** $\Sigma = I_1+I_2+I_3+I_4$, used for event detection, WBF estimation and a lightweight TinyML classifier. The second is the pair of **normalised difference signals** $\Delta X/\Sigma$ and $\Delta Y/\Sigma$, used for the insect's transit direction, angular velocity and, after calibration, an estimate of range (Jansson and Brydegaard, 2018).

Within six weeks the project aims to deliver a working prototype, measured performance and power figures, an unattended overnight run on battery, and a short outdoor feasibility trial. Insect classification is treated as a stretch goal that depends on the availability of labelled data.

# 1. Background

## 1.1 Why monitor flying insects optically

Insect populations underpin pollination, food webs and crop production. Some species, notably *Aedes* and *Anopheles* mosquitoes, transmit dengue, malaria and other diseases. Standard monitoring uses traps such as light, sticky, CO₂ and BG-Sentinel traps. Traps need repeated visits and manual identification, have time resolution of hours to days, and give only relative abundance (Saha et al., 2023). Light traps also *alter* the distribution they are trying to measure: lidar observations show insects being drawn towards a UV trap from about 40 m away (Kirkeby, Wellenreuther and Brydegaard, 2016).

## 1.2 Optical and lidar sensing of insects

When an insect crosses a light path, its body produces a slow change in the received signal. Its wings superimpose a fast modulation at the WBF and its harmonics. This signature has been exploited by several instruments:

- **Scheimpflug lidar** uses a continuous-wave (CW) laser and a tilted line-scan camera to record thousands of insects per hour, with range resolved along transects of 100–500 m. It separates insects from bats and birds by optical size, and resolves daily activity patterns (Kirkeby et al., 2016; Malmqvist et al., 2018).
- **Close-range multi-channel optical sensors** combined with machine learning classify agricultural pest species in flight with over 80% accuracy. Classifiers using the full spectrum outperform those using the WBF alone (Kirkeby et al., 2021).
- **Low-cost bistatic extinction sensors** (eBoss, about US$2,000) have measured absolute insect density (insects/m³) and biomass (mg/m³) at 1-minute resolution over a 9-month campaign. Activity was strongly dependent on temperature, wind and humidity (Saha et al., 2023).
- **Automated event detection** is a bottleneck because more than 99% of recorded data contains no insect. Supervised learning (RUSBoost, multilayer perceptrons) and unsupervised changepoint detection can both remove most of the manual review (Vannoy et al., 2023).

## 1.3 Quadrant detectors for insect sensing

A QPD is a single photodiode divided into four segments separated by a narrow gap. It is widely used for beam alignment and position sensing. Placed in the focal plane of a telescope, it measures how light from an insect is shared between four parts of the field of view. Jansson and Brydegaard (2018) showed that a passive, kHz-rate telescope-and-quadrant receiver can quantify insect activity and dispersal using only sunlight. Lidar has since tracked the real-time dispersal of malaria vectors in the field (Jansson et al., 2021). Infrared light sensors can record mosquito WBF rapidly enough for species identification (Kim et al., 2021), and optical sensing has been used to count mosquitoes (Wang et al., 2020).

Previous systems relied on laboratory-grade digitisers, mains power and PC post-processing, attended by an operator. **The novelty of this project** is a complete acquisition chain that runs **unattended on a battery** and does the signal processing **at the edge**, on a microcontroller costing a few tens of dollars. Only compact event records (time, WBF, direction, class) then need to be stored or transmitted, which saves both data volume and energy.

# 2. Problem statement, aim and objectives

## 2.1 Problem statement

Existing optical insect sensors are either expensive, range-resolved lidars that produce hundreds of gigabytes per night, or close-range sensors with a very small sampling volume. Both need an operator and mains power or a large battery. There is a need for a **low-cost, long-range, low-data-rate and low-power** sensor that can run by itself in the field, detect insects at tens of metres, measure their wing-beat signatures, resolve flight direction, and summarise this on the device. Outdoors, the main challenges are weak signals compared with the sky background, mains-light flicker, vibration, alignment, and the very small fraction of time in which an insect is present.

## 2.2 Aim

To build a **complete data acquisition system** around a telescope-coupled quadrant photodiode that:

- **acquires data by itself**, starting, detecting and recording insect events without an operator;
- **processes the data itself**, detecting insects, estimating their wing-beat frequency and resolving their direction of travel on the device, **or sends the data to a computer** for processing;
- **works on low energy**, running from a battery for at least one full night.

This is a feasibility step towards autonomous edge-AI mosquito monitoring.

## 2.3 Objectives

1. **Optics:** mount a refractor telescope and QPD so that the field of view at the target distance is known and stable, and align it on a dark termination target.
2. **Electronics:** design and build four matched TIA channels, with anti-alias filtering, that keep the sky-background level within the analogue-to-digital converter (ADC) range while resolving nA-level wing-beat modulation.
3. **Embedded DSP:** implement synchronised multi-channel sampling at ≥ 10 kHz per channel. On the device, compute $\Sigma$, $\Delta X/\Sigma$ and $\Delta Y/\Sigma$, detect events, and estimate WBF by FFT.
4. **Autonomous operation and data link:** make the system start on power-up, calibrate its own baseline, detect and log events, and recover from faults without an operator. Provide two output paths: compact event records stored on an SD card or sent over Bluetooth Low Energy (BLE), and event waveforms sent to a computer over USB, with a receiver program on the computer for further processing.
5. **Low energy:** measure the current drawn in each operating mode, reduce it (duty-cycling, sleep, sending events instead of raw data), and demonstrate at least 12 hours of unattended operation from a battery.
6. **Calibration:** verify WBF accuracy with a modulated light source, verify the position response with a moving spot, and test range estimation against targets at known distances.
7. **Edge AI (stretch):** train and deploy a small classifier (for example, mosquito-band vs. other) using labelled recordings, and report its accuracy honestly, including its limits.
8. **Field trial:** run outdoor sessions at dusk, when insect activity peaks (Malmqvist et al., 2018), and report the detection rate, usable range, energy use and failure modes.

## 2.4 Scope

| In scope | Out of scope |
|---|---|
| Complete prototype, calibration and outdoor trials | Weatherproof, multi-week field deployment |
| Unattended battery operation for at least one night (≥ 12 h) | Solar charging and long-range networking (e.g. LoRa, cellular) |
| WBF, transit time, direction and relative signal size | Confirmed species identification in the field |
| Range estimation as an experimental, calibrated quantity | Absolute population density or disease-risk estimates |
| A binary or few-class classifier, if labelled data allow | Large multi-species classification |

# 3. Working principle

## 3.1 Signal from a single insect

Sunlight, or an optional infrared source, illuminates an insect crossing the telescope's field of view. The telescope is aimed at a **dark termination**, such as a box lined with black cloth. The scattered light from the insect is then much brighter than the background ("dark-field" detection), as in passive kHz lidar (Jansson and Brydegaard, 2018). The total received power is

$$P(t) = P_\text{bg} + P_\text{body}(t) + P_\text{wing}(t)$$

$P_\text{bg}$ is the slowly varying background. $P_\text{body}$ is a smooth bump lasting the transit time, typically 10–300 ms. $P_\text{wing}$ is a periodic modulation at the fundamental WBF $f_0$ and its harmonics $2f_0, 3f_0, \ldots$. Mosquito WBFs lie roughly in the 300–900 Hz band, depending on species, sex and temperature, with males higher than females. Many non-target insects such as moths, flies and beetles beat their wings well below 300 Hz.

## 3.2 Quadrant photodiode equations

The quadrants are labelled A (top right), B (top left), C (bottom left) and D (bottom right), and the TIA output voltages are $V_A \ldots V_D$. The device computes:

$$\Sigma = V_A + V_B + V_C + V_D$$

$$x = \frac{(V_A + V_D) - (V_B + V_C)}{\Sigma}, \qquad y = \frac{(V_A + V_B) - (V_C + V_D)}{\Sigma}$$

- $\Sigma$ is proportional to the total light from the insect. It carries the body signal and the wing-beat modulation used for detection, WBF and classification.
- $x$ and $y$ range from −1 to +1 and give the position of the insect's image on the detector. Because they are normalised by $\Sigma$, they do not depend on how bright the insect is. Over time, $x(t)$ and $y(t)$ give the **direction of travel**. Combined with the transit time, they give **angular velocity**:

$$\omega \approx \frac{\theta_\text{FOV}}{\tau_\text{transit}}, \qquad \theta_\text{FOV} \approx \frac{d_\text{QPD}}{f_\text{tel}}$$

For example, a 3 mm QPD behind a 500 mm focal-length telescope views a field of about 6 mrad. That is roughly 30 cm wide at 50 m.

**Important:** the position must be computed from the **DC-coupled** signals. If the signals were band-pass filtered first, the slow body component that carries position information would be removed. The 100–1000 Hz band-pass named in the project brief is therefore applied only to the copy of $\Sigma$ used for WBF analysis.

## 3.3 Range estimation

A telescope focused on the termination produces a sharp image only for objects near that distance. A nearer insect forms a *defocused*, larger image. How that image is shared between the quadrants, and how its signal moves from one quadrant to the next during a transit, therefore depends on distance. Jansson and Brydegaard (2018) used quadrant information of this kind with a passive telescope receiver. This project will not assume a theoretical model. Instead it will **calibrate empirically** with targets at known distances (Section 5) and report the achievable range accuracy, or show that it is not achievable with this hardware.

# 4. System design

## 4.1 Block diagram

**Telescope + optical filter → QPD (4 segments) → 4 × TIA → anti-alias low-pass → microcontroller ADC → on-device DSP (Σ, x, y, event detection, FFT, classifier) → event records (SD card / BLE) and event waveforms (USB) → computer receiver program**

**Battery → power switches and regulators → analogue front end and microcontroller, controlled by a schedule and light-level logic (Section 4.8)**

The system has three subsystems: the **sensor** (optics, QPD and amplifiers), the **acquisition and processing unit** (microcontroller and firmware), and the **data and power subsystem** (storage, data link to the computer, battery and power management).

## 4.2 Optics

- **Telescope:** a small refractor (70–100 mm aperture, 400–700 mm focal length) on a rigid tripod or mount. A refractor avoids the central obstruction of a reflecting telescope.
- **Detector:** a silicon quadrant photodiode with 2–10 mm total active area, such as the Hamamatsu S4349 or an equivalent part, placed at the prime focus or after a short relay. A commercial module with built-in sum and difference outputs, such as the Thorlabs PDQ series, is a fallback if building the amplifiers is delayed.
- **Filtering:** a long-pass or band-pass filter matched to the illumination reduces visible-light background. Polarisation filtering may be explored if time allows.
- **Termination:** a black, matte target box at 20–100 m. The telescope must **never be pointed at or near the Sun**.

## 4.3 Transimpedance amplifiers

Each segment feeds a TIA built with a low-noise FET-input op-amp; a quad package keeps the channels matched. The output is $V = I_\text{ph} R_f$. For a feedback resistor $R_f$ and total input capacitance $C_\text{in}$ (photodiode plus op-amp), the feedback capacitor for a closed-loop bandwidth $f_c$ is approximately

$$C_f \approx \frac{1}{2\pi R_f f_c}$$

For example, $R_f$ = 1 MΩ and $f_c$ = 10 kHz give $C_f$ ≈ 16 pF. $C_f$ must also be large enough for stability given the op-amp's gain–bandwidth product and $C_\text{in}$ (Analog Devices, n.d.). Gain will be chosen so that the brightest expected background stays below about 70% of the ADC full scale, leaving headroom. A switchable $R_f$ (for example 100 kΩ / 1 MΩ / 10 MΩ) will cover day and dusk conditions. A light reverse bias on the photodiode may be used to reduce its capacitance. All four channels are designed identically and their relative gains are measured and corrected in software.

## 4.4 Signal conditioning

- **Anti-alias filter:** a second-order low-pass at about 3–4 kHz on each channel. This keeps the 2nd and 3rd wing-beat harmonics, which carry classification information (Kirkeby et al., 2021), and prevents aliasing at 10 kHz sampling.
- **Mains flicker:** in Sri Lanka the mains frequency is 50 Hz, so artificial lighting flickers at 100 Hz and its harmonics. This will be removed in software with notch filters, and field sites will be chosen away from street lights where possible.
- **ADC range:** all signals are kept within 0–3.3 V. Neither board tolerates 5 V on its analogue inputs.

## 4.5 Edge computing platform

| Feature | Arduino Nano 33 BLE Sense Rev2 | Raspberry Pi Pico (RP2040) |
|---|---|---|
| CPU | nRF52840, Cortex-M4F, 64 MHz, **hardware floating point**, CMSIS-DSP | Dual Cortex-M0+, 133 MHz, **no FPU** (fixed-point DSP needed) |
| Memory | 1 MB flash, 256 KB RAM | 2 MB flash, 264 KB RAM |
| ADC | 12-bit SAADC, up to 200 ksps shared; 8 analogue pins | 12-bit, 500 ksps shared; **only 3 ADC pins exposed** (GP26–28) |
| 4-channel QPD | Direct: A0–A3 at 10 kHz each (40 ksps total) | Needs either an external 4-channel SPI ADC, or **analogue Σ, ΔX, ΔY** generated with op-amps and fed to the 3 ADC pins |
| Connectivity | BLE, USB | USB (Pico W adds Wi-Fi) |
| TinyML | TensorFlow Lite Micro and Edge Impulse well supported | Supported, but slower without an FPU |

**Choice:** the Nano 33 BLE Sense Rev2 is the primary platform. It is named in the brief, reads four channels directly, and has the floating-point unit and CMSIS-DSP library needed for real-time FFTs. The Pico is a documented alternative, using an analogue sum-and-difference front end. The Pico 2 (RP2350, Cortex-M33 with FPU) is a possible upgrade. The ADC multiplexes channels in round-robin order, so each channel is sampled slightly later than the previous one. This skew (a few µs) is negligible compared with a wing-beat period of more than 1 ms, but it will be measured.

## 4.6 Firmware pipeline

1. **Acquisition:** timer- or PPI-triggered ADC scans of the four channels at 10 kHz per channel, using EasyDMA, into a circular buffer of about 1 s.
2. **Baseline tracking:** a running estimate of the background mean and noise $\sigma$ for $\Sigma$ (an exponential moving average or running median).
3. **Event detection:** an event starts when $\Sigma - \text{baseline} > k\sigma$ (initially $k$ = 4–6) and must last at least 10 ms; shorter blips such as raindrops and dust are rejected (Saha et al., 2023). A pre-trigger buffer keeps the start of the event. A changepoint-based detector (Vannoy et al., 2023) will be compared offline using the logged data.
4. **Features per event:** start time, transit time, peak and mean $\Sigma$, body and wing components (the body component is estimated with a sliding minimum filter one wing-beat wide, as in Kirkeby et al., 2016), the $x(t), y(t)$ start and end points, and the direction and angular velocity. From a 512- or 1024-point real FFT (`arm_rfft_fast_f32`; 9.8–19.5 Hz resolution at 10 kHz, zero-padded for short events): $f_0$, harmonic amplitudes and their ratios, spectral centroid, and a band-power ratio.
5. **Classification (stretch):** a small dense neural network (20–40 inputs, under 20 KB) or a decision tree, deployed with TensorFlow Lite for Microcontrollers or Edge Impulse.
6. **Output:** one compact record per event (about 64 bytes) sent over USB serial or BLE, or logged to an SD card. A **raw-capture mode** streams the full 4-channel waveforms around each event to a laptop to build the training and validation dataset.

## 4.7 Autonomous operation and data handling

The system is designed to run by itself from power-up to shutdown:

- **Start-up:** on power-up the firmware runs a self-test (ADC readings within range, SD card present, battery voltage). It then measures the background for a few seconds, sets the TIA gain range and the detection threshold, and starts acquiring. No operator input is needed.
- **Continuous operation:** the baseline and noise level are tracked continuously, so the threshold follows changes in sky brightness at dusk. A **hardware watchdog** restarts the firmware if it stops responding, and every restart is logged.
- **Timestamps:** the time is set from the computer at start-up and kept by the microcontroller's real-time counter. A battery-backed real-time clock module (DS3231) will be added if drift over a night exceeds a few seconds.
- **Status log:** once a minute the system records a short status line (battery voltage, background level, noise level, events in the last minute, temperature from the on-board sensor), so that the conditions behind every result are known.

The system supports three ways of handling data, chosen by a setting in the firmware:

| Mode | What is kept or sent | Link | Typical data rate | Use |
|---|---|---|---|---|
| **A. Edge processing** (default) | One ~64-byte record per event: time, transit time, peak Σ, $f_0$, harmonics, direction, angular velocity, class | SD card; BLE when a computer or phone is in range | Under 10 kB per hour at 100 events per hour | Unattended field runs at the lowest energy |
| **B. Event forwarding** | Record plus the 4-channel waveform for about 0.5 s around each event | SD card, or USB to a computer | About 40 kB per event | Building datasets; processing on the computer |
| **C. Raw streaming** | All four channels continuously | USB to a computer | 80 kB/s (about 7 GB per day) | Bench tests and calibration only |

Raw streaming at 10 kHz × 4 channels × 2 bytes is too fast for BLE and costs too much energy to keep up for long, so it is used only on the bench. In Mode A the microcontroller reduces the data by a factor of about 10,000 before anything is stored or sent. This is the main reason the edge approach saves energy.

On the computer, a **receiver program** written in Python reads the USB or BLE stream and the SD-card files. It saves the events in a standard format (CSV for records, NumPy or HDF5 for waveforms), plots them live, and runs the offline analysis: changepoint detection, classifier training and comparison with the on-device results.

## 4.8 Low-energy design

The target is an **average power of 0.25 W or less**, so that a 2,000 mAh Li-ion cell (about 7.4 Wh) lasts at least one night (≥ 12 h), and a common 10,000 mAh power bank (about 37 Wh) lasts several nights. The estimates below are starting values and will be replaced by measurements (experiment E7):

| Part | Estimated current at 3.3 V | Notes |
|---|---|---|
| Four TIA channels and filters | 2–8 mA | Choose a low-power, low-noise op-amp; the supply is switched off when the system sleeps |
| Microcontroller: sampling and processing | 5–15 mA | 40 ksps ADC with DMA; CPU sleeps between buffers and wakes only to process |
| BLE radio | Under 1 mA average | Short bursts only to send event records |
| SD card | 1–5 mA average | Writes in large blocks, a few times a minute, instead of per event |
| **Total while acquiring** | **About 10–30 mA (0.03–0.1 W)** | Plus regulator losses |
| **Sleep** | **Under 0.1 mA (target)** | Front end off; real-time counter running |

Ways the system will save energy:

1. **Process at the edge and send only events.** Sending a 64-byte record uses far less radio and storage energy than streaming raw data.
2. **Operate only when insects fly.** Insect activity peaks at dusk and dawn (Malmqvist et al., 2018). A schedule, together with the measured sky brightness, turns acquisition on during those periods and puts the system to sleep at other times.
3. **Sleep between ADC buffers.** The ADC fills a buffer by DMA while the CPU waits in a low-power state. The CPU wakes only to check a buffer and to analyse the rare buffers that contain an event.
4. **Switch off what is not used.** The board's power LED and unused on-board sensors are disabled. The analogue front end is powered through a switch that the microcontroller controls.
5. **Batch the storage and radio.** Records are collected in RAM and written to the SD card or sent over BLE in groups.
6. **Optional analogue wake-up (to be tested).** A low-power comparator on a filtered Σ signal could wake the microcontroller only when light changes quickly. This would save more energy, but it could miss the start of an event. It will be compared with continuous sampling, and used only if it does not reduce detection.

Battery voltage and current are logged throughout every run, so the final report can give the measured energy per hour and per event for each mode.

# 5. Methodology and experiments

| Exp. | Purpose | Method | Pass criterion (6-week target) |
|---|---|---|---|
| E1 Electronics bench | TIA gain, bandwidth, noise, channel matching | LED driven by a function generator illuminating each quadrant; oscilloscope and ADC readout | All 4 channels respond; gains matched within 5% after correction; −3 dB bandwidth ≥ 3 kHz |
| E2 WBF accuracy | Validate the FFT and $f_0$ estimate | LED square or sine modulation at 10 known frequencies (100–1000 Hz), plus a rotating chopper or fan blade as an "artificial insect" | $f_0$ within ±2% (or ±10 Hz) of the true value |
| E3 Position response | Validate $x, y$ and direction | A small spot or moving bead/pin moved across the field on a linear stage or pendulum | Monotonic $x$ response; correct direction in ≥ 95% of passes |
| E4 Range calibration | Test range from quadrant information | Identical small targets (a pendulum or a wire swept across the beam) at ≥ 5 known distances | Report the distance–feature curve and range error; feasibility, not a fixed accuracy |
| E5 Controlled insects | Real wing-beat signals with ground truth | Insects released in a mesh cage in the field of view, with smartphone slow-motion video as reference | Report detection recall, precision and WBF distribution per insect group |
| E6 Outdoor trial | Feasibility in real conditions | 2–3 sessions at dusk and dawn, with weather, light level and alignment logged | Report events per hour, usable range and failure modes |
| E7 Power and autonomy | Low energy and unattended operation | Measure current in each mode (sampling, processing, BLE, SD, sleep) with a USB power meter and a shunt resistor; then an unattended overnight run on battery, started only by switching on | Average power ≤ 0.25 W; ≥ 12 h on battery with no operator; no data lost; every restart logged |
| E8 Data link | Data reaches the computer correctly | Compare on-device records with the same events processed on the computer from the forwarded waveforms; test BLE range | On-device and computer values of $f_0$ agree within 2%; no lost or corrupted records |

**Evaluation metrics.** WBF error (Hz and %), position linearity, range error, detection recall and precision, and the Matthews Correlation Coefficient (MCC) for detection and classification. MCC is used because insect events are rare compared with empty data (Vannoy et al., 2023). Engineering metrics are processing latency per event, CPU load, RAM use, average power, energy per event, hours of operation per charge, and the fraction of data lost. Classifier data will be **split by session**, not by event, so that the reported accuracy is not inflated; models that perform well on one session often fail on the next (Vannoy et al., 2023). Controlled insect specimens will be obtained following departmental guidance, for example from a university or institute insectary, and handled without harm where possible.

# 6. Work plan (six weeks)

| Work package | W1 | W2 | W3 | W4 | W5 | W6 |
|--------------------------------------------------------|:----:|:----:|:----:|:----:|:----:|:----:|
| Literature review, parts, safety approval, test plan | ● | | | | | |
| TIA and filter design, simulation, single-channel build | ● | ● | | | | |
| Four-channel build, E1 bench tests | | ● | ● | | | |
| Firmware: sampling, Σ/x/y, event detection, FFT (E2) | | ● | ● | ● | | |
| Telescope alignment, position and range calibration (E3, E4) | | | ● | ● | | |
| Autonomous mode, SD/BLE/USB output, computer receiver program (E8) | | | ● | ● | | |
| Power measurement and optimisation; overnight battery run (E7) | | | | ● | ● | |
| Controlled insect tests and dataset (E5); classifier (stretch) | | | | ● | ● | |
| Outdoor trials (E6) and analysis | | | | | ● | ● |
| Final report, demonstration and presentation | | | | | | ● |

**Milestones:** M1 (end of W1) parts confirmed and safety approved; M2 (W2) one channel working end-to-end; M3 (W3) four channels sampled with Σ/x/y on the device; M4 (W4) WBF and position validated, and data reaching the computer; M5 (W5) overnight battery run completed, insect dataset recorded and go/no-go decision on outdoor trials; M6 (W6) demonstration and report.

# 7. Resources

- **Optics:** refractor telescope (70–100 mm), rigid mount, focuser adaptor for the QPD, optical filters, black termination box.
- **Electronics:** quadrant photodiode, quad low-noise FET-input op-amp, precision resistors and C0G capacitors, prototyping PCB or stripboard, shielded enclosure, low-noise linear regulator, Arduino Nano 33 BLE Sense Rev2 (and a Raspberry Pi Pico as backup), microSD module, DS3231 real-time clock module (if needed).
- **Power:** 2,000 mAh Li-ion cell with protection and charger board, or a 10,000 mAh USB power bank; load switch (MOSFET) for the analogue front end; USB power meter and a shunt resistor for current measurement.
- **Test equipment:** oscilloscope, function generator, multimeter, LED test sources, linear stage or pendulum, smartphone with slow-motion video, temperature and humidity logger.
- **Software:** Arduino IDE / PlatformIO, CMSIS-DSP, TensorFlow Lite Micro or Edge Impulse, Python (NumPy, SciPy, scikit-learn) for offline analysis.

# 8. Risks and mitigation

| Risk | Likelihood | Mitigation / fallback |
|---|---|---|
| Insect signal too weak against the sky background | High | Dark termination, optical filtering, dusk sessions, shorter range first; record the distance at which signals become unusable |
| TIA saturation or oscillation | Medium | Switchable gain; simulate in SPICE first; check stability with an oscilloscope before connecting the ADC |
| Mains flicker and electrical noise | Medium | Shielding, battery operation outdoors, software notch filters at 100 Hz and harmonics |
| Vibration or misalignment of the telescope | Medium | Rigid mount; re-check alignment with an LED at the termination before each session |
| Pico has only 3 ADC inputs | Known | Use the Nano 33 BLE Sense, or analogue Σ/ΔX/ΔY on the Pico |
| Too few labelled insects for TinyML | High | Deliver detection, WBF and direction as the core result; classification becomes future work |
| Power use higher than estimated | Medium | Measure early (W4); use schedule-based sleep and Mode A only; fall back to a larger power bank |
| Firmware hangs or SD card errors during an unattended run | Medium | Hardware watchdog; status log every minute; files closed and reopened regularly so data are not lost |
| BLE too slow or short-range | Medium | BLE only for event records; waveforms stored on SD or sent over USB |
| Late delivery of parts | Medium | Start with a single photodiode channel on the bench; use a commercial QPD module as a fallback |
| Weather limits outdoor work | Medium | Schedule several candidate sessions; the core results come from the bench and controlled tests |

# 9. Safety and ethics

- **Solar hazard:** never point the telescope at or near the Sun. Fit a lens cap when not in use. The QPD and eyes can be damaged instantly.
- **Lasers and LEDs:** passive operation is the default. Any active illumination will use eye-safe (Class 1) infrared sources, kept away from head height and public areas, and approved under the department's laser-safety procedure before use.
- **Electrical and field safety:** low-voltage battery supplies outdoors; Li-ion cells used only with protection circuits and charged under supervision; work in pairs; get the site owner's permission.
- **Animals:** the method is non-invasive. Controlled insect tests will follow institutional guidance, and insects will be contained so that none are released into a new area.

# 10. Expected outcomes and deliverables

1. A complete, battery-powered data acquisition system: a telescope–QPD receiver with four calibrated TIA channels, the acquisition and processing unit, and its schematics.
2. Open-source firmware that runs unattended, performing real-time Σ/x/y computation, event detection, WBF estimation and compact event logging on the Nano 33 BLE Sense, with the three data modes.
3. A computer receiver and analysis program for the forwarded data.
4. A measured power budget for each mode and the results of an unattended overnight battery run.
5. Calibration results for WBF accuracy, position response, channel matching and range estimation.
6. A labelled dataset of controlled and outdoor insect events, with an offline comparison of threshold and changepoint detection.
7. (Stretch) A TinyML classifier deployed on the device, with session-split accuracy and MCC.
8. A final report and demonstration stating clearly what works, at what range and under what conditions, and what is needed for future edge-AI mosquito monitoring.

# References

Analog Devices (n.d.) 'Programmable-gain transimpedance amplifiers maximize dynamic range in spectroscopy systems', *Analog Dialogue*. Available at: https://www.analog.com/en/resources/analog-dialogue/articles/programmable-gain-transimpedance-amplifiers.html (Accessed: 25 November 2026).

Arduino (2025) *Nano 33 BLE Sense Rev2 user manual* (ABX00069). Available at: https://docs.arduino.cc/resources/datasheets/ABX00069-datasheet.pdf (Accessed: 25 November 2026).

Jansson, S. and Brydegaard, M. (2018) 'Passive kHz lidar for the quantification of insect activity and dispersal', *Animal Biotelemetry*, 6, 6. doi:10.1186/s40317-018-0151-5.

Jansson, S., Malmqvist, E., Mlacha, Y., Ignell, R., Okumu, F., Killeen, G. *et al.* (2021) 'Real-time dispersal of malaria vectors in rural Africa monitored with lidar', *PLOS ONE*, 16(3), e0247803. doi:10.1371/journal.pone.0247803.

Kim, D., DeBriere, T.J., Cherukumalli, S., White, G.S. and Burkett-Cadena, N.D. (2021) 'Infrared light sensors permit rapid recording of wingbeat frequency and bioacoustic species identification of mosquitoes', *Scientific Reports*, 11, 10042. doi:10.1038/s41598-021-89644-z.

Kirkeby, C., Wellenreuther, M. and Brydegaard, M. (2016) 'Observations of movement dynamics of flying insects using high resolution lidar', *Scientific Reports*, 6, 29083. doi:10.1038/srep29083.

Kirkeby, C., Rydhmer, K., Cook, S.M., Strand, A., Torrance, M.T., Swain, J.L., Prangsma, J., Johnen, A., Jensen, M., Brydegaard, M. and Græsbøll, K. (2021) 'Advances in automatic identification of flying insects using optical sensors and machine learning', *Scientific Reports*, 11, 1555. doi:10.1038/s41598-021-81005-0.

Malmqvist, E., Jansson, S., Zhu, S., Li, W., Svanberg, K., Svanberg, S., Rydell, J., Song, Z., Bood, J., Brydegaard, M. and Åkesson, S. (2018) 'The bat–bird–bug battle: daily flight activity of insects and their predators over a rice field revealed by high-resolution Scheimpflug Lidar', *Royal Society Open Science*, 5(4), 172303. doi:10.1098/rsos.172303.

Raspberry Pi Ltd (n.d.) *Raspberry Pi Pico-series C/C++ SDK: hardware APIs (ADC)*. Available at: https://www.raspberrypi.com/documentation/pico-sdk/hardware.html (Accessed: 25 November 2026).

Saha, T., Genoud, A.P., Williams, G.M. and Thomas, B.P. (2023) 'Monitoring the abundance of flying insects and atmospheric conditions during a 9-month campaign using an entomological optical sensor', *Scientific Reports*, 13, 15606. doi:10.1038/s41598-023-42884-7.

Vannoy, T.C., Sweeney, N.B., Shaw, J.A. and Whitaker, B.M. (2023) 'Comparison of supervised learning and changepoint detection for insect detection in lidar data', *Remote Sensing*, 15(24), 5634. doi:10.3390/rs15245634.

Wang, J., Zhu, S., Lin, Y., Svanberg, S. and Zhao, G. (2020) 'Mosquito counting system based on optical sensing', *Applied Physics B*, 126, 28. doi:10.1007/s00340-019-7361-2.

*Note on citations:* the project brief cites three of these papers under different authors or article numbers ("Genoud et al., 2018", "Malmqvist et al., 2016" and "Nogueira et al., 2023"). The entries above have been checked against the publishers' DOI records.
