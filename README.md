# Irregular Clock

How long until I've been alive for a prime number of days?

I built this Arduino clock to count down to those irregular occasions. At 114 days old, the next prime is 127, so the clock shows 13 days to go. At 127 days the whole display starts blinking at random. The following day it starts counting down again, this time to 131.

## Reading the display

The moving tree shows the number of **days left**, not my age. Each shape is a Matula tree, a way of drawing a whole number using its prime factors. For example, 6 has two factors, 2 and 3, so its tree has two branches at the root, one for each factor.

The dots on either side move at intervals taken from the sketch's list of primes. On startup the clock runs through the tree designs and tests the blinking pattern before showing the countdown.

## Building one

I tested this on an Arduino Nano with an ATmega328P (SMD) and FTDI USB interface.

| Module | Nano connections |
| --- | --- |
| Mod4 MAX7219 8×32 LED matrix | DIN → D11, CLK → D13, CS → D10 |
| DS1307 real-time clock | SDA → A4, SCL → A5 |

1. Install the Arduino libraries `MD_MAX72XX`, `Chronos` and `RTClib`.
2. Open [irregularclock.ino](irregularclock.ino). Set `DoB` to your birth date in the order year, month, day, hour, minute. Leave the time at midnight to count calendar days.
3. Check the display settings. The sketch uses four 8×8 modules and the `PAROLA_HW` layout.
4. Upload the sketch and open the Serial Monitor at **9600 baud**.

## Setting the clock

After the startup sequence, the Serial Monitor prints the clock time, age in days and days to the next prime. The sketch recalculates when the day changes.

To set the DS1307, select **Newline** in the Serial Monitor and send the local date and time in `YYYY-MM-DDTHH:MM:SS` format, for example `2024-04-11T14:30:00`. The sketch echoes the input and prints the recalculated values. Check the `Now` line to confirm the setting.

## Limits and ideas

The tree drawings live in program memory (`PROGMEM`) to save RAM. The lookup tables stop at 44 days, and the one-day entry has zero width. Longer countdowns can run past the tables. One idea for later is to save the LED brightness in EEPROM.

*Irrational activities to perform on irregular days — gamble, pray, drink, dance, argue.*
