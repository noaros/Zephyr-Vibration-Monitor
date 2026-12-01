# Zephyr-Vibration-Monitor
Low-power vibration monitor on STM32L552 with Zephyr: BMI160 SPI/DMA driver, CMSIS-DSP features, on-device int8 anomaly detection, power-loss-safe logging, MCUboot signed updates, CI with hardware-in-the-loop tests.

<hr>

I have experimented with various ways of working with Claude, in an attempt to gain understanding while maintaining control. Some attempts were better than others. This project represents a new way of dividing up the work, with a precise definition of ownership. I make the design and engineering decisions, and understand the system.

1. **Design:** making the design decisions (architecture, peripheral setup, clocks, data flow, error handling).
2. **Engineering:** using judgement to change the outcome, especially diagnosing and fixing problems, including catching the AI's mistakes.
3. **Understanding:** knowing the concepts and design of all of it, the bugs that occurred and their causes, and, for the hardware, concurrency and data-integrity code, what each part protects against.

In support of the above, this project contains both a log for both decisions and bugs.
