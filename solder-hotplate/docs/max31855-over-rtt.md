# Reading the MAX31855 and printing over RTT

This branch is a reference implementation.
Try doing it yourself on `main` first,
and use `git diff main reference/max31855-rtt` to cross-check afterwards.

The goal is to read the thermocouple temperature from the MAX31855 once a second,
and print it to your computer over the SWD debug wires.

## 1. Read the datasheet first

Everything you need is in the [MAX31855 datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX31855.pdf).
Look for these:

- The maximum SCK frequency (in the electrical characteristics table).
- Which SPI mode to use. Check on which clock edge the data changes,
  and on which edge it should be read.
- How long a conversion takes.
  This tells you how often it makes sense to read.
- The memory map table. A read returns 32 bits.
  Figure out which bits hold the thermocouple temperature,
  the internal (cold junction) temperature and the fault flags,
  and how much one bit is worth in °C.

Note that the chip has no MOSI pin. You only clock data out of it.

## 2. Find the pins in the schematic

Open `hotplate.kicad_sch` and follow the MAX31855's SCK, SO and CS nets to the STM32.
SPI1 SCK and MISO are already configured in the `.ioc`, but CS is not.
CS is driven by software here (`SPI_NSS_SOFT`), so it's a plain GPIO output.

## 3. Configure it in STM32CubeMX

Open `solder-hotplate.ioc`.

- Set the CS pin as `GPIO_Output` and give it a label (e.g. `MAX31855_CS`).
  Think about whether CS should start out high or low. Set the initial level accordingly in System Core → GPIO.
- In Connectivity → SPI1, compare the computed baud rate with the datasheet's maximum.
  Change the prescaler if needed.
- Generate the code and look at what changed in `main.c` and `main.h`.

Only write your own code between `USER CODE BEGIN` and `USER CODE END`.
Everything else is overwritten when you regenerate.

## 4. Read a frame

Write a function that pulls CS low, reads 4 bytes with `HAL_SPI_Receive`, and pulls CS high again.
Assemble the bytes into a `uint32_t`. The datasheet says which byte comes first.

Then decode it.
Both temperatures are signed, and neither of them starts at bit 0.
A cast to `int16_t` followed by a right shift is one way to keep the sign.

## 5. Print over SWD with SEGGER RTT

The STM32C0 is a Cortex-M0+, which has no SWO pin for trace output.
RTT works instead. The firmware writes into a ring buffer in RAM,
and the J-Link reads it through the debug port while the program runs.

1. Get the RTT sources. They ship with the J-Link software as `Samples/RTT/SEGGER_RTT_V*.tgz`.
   Copy `RTT/SEGGER_RTT.c`, `RTT/SEGGER_RTT.h`, `RTT/SEGGER_RTT_printf.c` and `Config/SEGGER_RTT_Conf.h` into the project
   (and keep the license file with them).
   Skip the `Syscalls` folder because `Core/Src/syscalls.c` already provides those functions.
2. Add the `RTT` and `Config` folders to the include paths.
   In CubeIDE this is Project → Properties → C/C++ Build → Settings → MCU GCC Compiler → Include paths.
   Do it for both the Debug and Release configurations.
3. Call `SEGGER_RTT_Init()` once at startup, then print with `SEGGER_RTT_WriteString()` or `SEGGER_RTT_printf()`.

`SEGGER_RTT_printf` doesn't support `%f`.
Print the temperature as integers instead (e.g. whole degrees and hundredths),
and don't forget about negative values.

## 6. Run it

Start a debug session in CubeIDE with the J-Link and resume the program.
While it's running, open a terminal and run `JLinkRTTClient`.
It's bundled with CubeIDE under `plugins/com.st.stm32cube.ide.mcu.externaltools.jlink.linux64_*/tools/bin/`.

## Troubleshooting

- A raw frame of `0x00000000` or `0xFFFFFFFF` means the chip isn't answering.
  Check its power, the CS pin (it's on TP2) and the SPI clock speed.
- An open circuit fault means the thermocouple is disconnected or broken.
- Nothing in `JLinkRTTClient` usually means the program is still halted in the debugger,
  or `SEGGER_RTT_Init()` hasn't run yet.
