# Decisions

<!-- One entry per decision, numbered D-001, D-002, ...
## D-NNN: Title
- Decision:
- Options considered:
- Why:
-->

## D-001: Zephyr version and workspace layout
- Decision: Zephyr 4.5.0 (latest stable), pinned to that release, in an application-as-manifest workspace (T2): this repo's west.yml pins Zephyr and the modules it needs.
- Options considered:
  - Version: 4.5.0 (latest stable); 3.7.0 LTS.
  - Layout: application-as-manifest (T2); freestanding application; application inside the Zephyr tree (T1).
- Why:
  - Version: This is a demo project, not a product in the field that needs years of security fixes, so there's no need for LTS. The newest release means the project matches current Zephyr docs and what new projects start on, and the skills carry forward to future versions. Because the version is pinned, the build stays reproducible even after 4.5's support ends in October 2027. For a shipped product, I'd use LTS for its longer stretch of security and bug fixes and its stable APIs, unless we needed specific features of newer versions.
  - Layout: The pin lives in this repo, so anyone who clones it gets the same build. It's also the layout Zephyr recommends: its docs point to the example-application repository, which uses this layout, as the reference for new applications.

## D-002: BMI160 driver
- Decision: Write my own out-of-tree Zephyr driver for the BMI160, kept in this repo as a module, using the sensor's hardware FIFO.
- Options considered: Zephyr's upstream BMI160 driver as-is; my own out-of-tree driver; extending the upstream driver (patched copy or upstream contribution).
- Why:
  - The upstream driver (Zephyr 4.5.0) never uses the BMI160's 1024-byte FIFO: it reads one sample per data-ready interrupt, with a status read plus a data read over SPI each time.
  - At the sample rates vibration analysis needs (up to 1600 Hz, a new sample every 625 µs), any delay longer than one sample period, such as a flash write or running the model, overwrites a sample. Gaps in a window distort the FFT.
  - One interrupt per sample keeps the MCU from staying in deep sleep, which works against the low-power goal. With a FIFO watermark (e.g. 150 samples), it wakes about 150 times less often and reads each batch in one burst, which suits SPI DMA.
  - Upstream maps all interrupts to INT1; my own driver can use INT1 for the FIFO watermark and INT2 for any-motion wake-up.
  - Why not extend upstream: I want the driver's design to be mine from the start, built around my sampling pipeline rather than shaped by an existing driver's structure. And upstream review is slow and uncertain, so the project shouldn't wait on it.

## D-003: Sampling design
Decided in parts. Done: sample rate, axes, window length. Open: FIFO format, watermark level, hand-off to the processing thread, continuous vs. periodic sampling.
- Decision:
  - Sample rate: 1600 Hz accelerometer output data rate.
  - Axes: all 3 (X, Y, Z), each processed separately.
  - Window length: 1024 samples per FFT (0.64 s, 1.56 Hz bins) with a Hann window, averaging 4 spectra from windows overlapping by 50% (about 1.6 s of data per result). N is a Kconfig option.
- Options considered:
  - Sample rate: 400 Hz, 800 Hz, 1600 Hz (the BMI160's accelerometer rates are 12.5 × 2ⁿ Hz, so these are the choices near the useful range).
  - Axes: all 3 processed separately; the 2 radial axes (perpendicular to the fan shaft); 1 radial axis; combined magnitude √(x²+y²+z²).
  - Window length: 256, 512, 1024, 2048 or 4096 samples (powers of two, as CMSIS-DSP's real FFT needs); one FFT per result, or several averaged.
- Why:
  - Sample rate: Imbalance shows up at the rotation frequency (1×), probably 50–100 Hz for a small 5 V fan (an estimate until I check the fan's RPM). 400 Hz sees up to 200 Hz, so it would show the 1× peak, but it isn't really enough even for imbalance. The 2× peak, the first harmonic that tells looseness apart from imbalance, could sit right at the 200 Hz limit, and the top of the range is unreliable: the sensor's filter weakens signals before the limit, and lets some energy above the limit fold back as false peaks just below it. The rule of thumb is to sample at about 2.5× the highest frequency of interest. Other faults show up higher: looseness as many harmonics (2×, 3×, ...), and a blocked intake as a change at the blade-pass frequency (blades × rotation frequency), which may be several hundred Hz. At 1600 Hz (the BMI160's maximum accelerometer rate) I can see up to 800 Hz, and by the 2.5× rule trust up to about 640 Hz. That covers 1×, 2× and the low harmonics comfortably. Blade-pass is covered if blades × rotation frequency stays under about 640 Hz (e.g. 7 blades at up to 90 Hz). If it's higher, no available rate fixes it, and blocked-intake detection would have to rely on something other than the blade-pass peak itself. At 800 Hz, blade-pass would likely be above the 400 Hz limit, and since the sensor's low-pass filter doesn't cut off sharply, it could fold back into the spectrum as a false peak that looks like a fault harmonic. The cost is twice the data and processing of 800 Hz, and less time before the FIFO fills: headerless, about 106 ms from empty, which the watermark level has to allow for. The fan's blade count and speed will settle whether blade-pass is covered once it arrives.
  - Axes: Faults show up in different directions. Imbalance and looseness are mostly radial (imbalance at 1× on both radial axes, looseness as harmonics). A blocked intake changes the blade-pass vibration, which is mostly axial, and in an overhung rotor like a fan, imbalance often shows axially at 1× too. Only all 3 axes see every fault I want to test, including the blocked intake. It also means the choice doesn't depend on how the sensor ends up mounted on the fan. Combined magnitude would need just one FFT, but it distorts the spectrum. With gravity left in, it shows mostly the vertical vibration. With gravity removed, the magnitude can never go negative, so a 1× vibration turns into a false 2× peak, and an imbalance that shakes both radial axes equally disappears completely. Collecting all 3 axes costs nothing extra at the sensor, since the BMI160's FIFO stores full X/Y/Z frames anyway (to verify in the datasheet). The cost is 3 FFTs per window, 3× the window RAM (if the window is 1024 samples, double-buffered int16 is 12 KB, well within the L552's 256 KB) and a 3× larger model input. The extra FFT time adds to awake time, which the power budget has to account for.
  - Window length: Every size separates the fault peaks, since harmonics are 50–100 Hz apart. Resolution matters for seeing small speed changes: a blocked intake may slow the fan, and a 2% drop from 75 Hz moves the 1× peak (the rotation frequency) down by 1.5 Hz, to 73.5 Hz, about one bin at 1024. Fitting a curve through the top 3 bins estimates a peak's frequency to a fraction of a bin, which makes that measurable, and blade-pass moves blades × as far (about 10 Hz for 7 blades), several bins. 256 and 512 are too coarse for this. 2048 and 4096 give finer bins but need the fan's speed to stay steady over 1.3–2.6 s, or the peaks smear and the extra resolution is lost, and they double or quadruple the RAM (about 20 KB at 1024: 12 KB of double-buffered 3-axis int16 windows plus 8 KB of float FFT scratch). The Hann window stops a window that doesn't hold a whole number of cycles from leaking a peak's energy into other bins, which would hide small nearby peaks and change peak heights; the cost is peaks about 2 bins wide. Averaging is there because a single FFT's bins are noisy: for random vibration each bin swings by about as much as its own value from window to window, and a longer FFT only makes more bins, each just as noisy. Averaging 4 spectra halves the swing, which matters for the weak features my faults show up in (looseness harmonics, blade-pass changes) and for a stable picture of normal for the threshold and the model. The 50% overlap lets samples near the Hann window's tapered edges count fully. The costs are about 1.6 s per result instead of 0.64 s, which is fine for monitoring, and twice the FFT work per second from the overlap. If the fan proves steady and 1024 can't separate peaks I need, I'll move to 2048, which is a Kconfig change.
