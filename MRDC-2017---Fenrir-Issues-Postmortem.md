On March 10, 2017, during Day 1 of the Competition during the Qualification Matches, after resolving a long list of subproblems, we resolved the "No data received" and "FAILSAFE" issues. Given the amount of time and effort involved, it would be best to document the entire process for future reference: how it was diagnosed, how it was resolved, and how it can prevent them from occurring again in future.

 - **Potential Issue:** To rule out an issue with the XBee's, we used `picocom` to ensure the that XBee's were in fact paired together, communicating, and configured at the correct baud rate.
   
   To test the connection using `picocom`:

     1. Run for example `picomon /dev/ttyUSB0 -b 56700`.
     2. Press `Ctrl-a, Ctrl-c` to enable local echo (i.e. see what you're typing).
     3. Type `+++` (not too fast).
     3. `OK` should print out if all is good.

 - **Symptom:** Uploading to the Arduino Mega would consistently timeout unless the Arduino Mega was manually rebooted.

   * **Issue:** The Arduino Mega's bootloader was bricked due to a known bug in the older Arduino bootloader caused by the "watchdog" feature in the Arduino `serialctl`.

   * **Diagnosis:** The [`avr-bootloader-test` project](https://github.com/illinoistechrobotics/avr-bootloader-test) was uploaded and ran. The test then failed.

   * **Solution:** The faulty Arduino Mega was connected to an AVR ISP Programmer to reflash it. *Importantly*, an older version of Arduino IDE (1.6) was required to run the *Tools -> Burn bootloader* command. Otherwise, Arduino IDE will fail to do so.

  * **Future:** When debugging "strange" issues with an Arduino Mega, running the [`avr-bootloader-test` project](https://github.com/illinoistechrobotics/avr-bootloader-test) rules out the possibility of the bootloader bug.

 - **Symptom:** `serialctl` display was noticeably lagging with joystick input.

   * **Issue:** I2C clock and data wires connecting the main Arduino Mega to the speed servo Arduino Uno's were mistakenly swapped when we attempted to re-soldering wires to the main Arduino Mega.

   * *Diagnosis:** The I2C clock and data lines were determined by locating their pin numbers on the [Arduino Uno schematic](https://www.arduino.cc/en/uploads/Main/Arduino_Uno_Rev3-schematic.pdf). Looking at the `ATMEGA328P-PU` module to the right, lines 28 and 27 are marked as `AD5/SCL` (clock) and `AD4/SDA` (data), respectively. 

   * **Solution:** The I2C clock and data wires were cut, restriped, and soldered with the opposite, correct pairings. A continuity test using a multimeter was conducted to ensure that the connection was good.

   * **Future:** All wires should be properly labeled to prevent mistakenly connecting the wrong wires. Additionally, the pins on the shield itself should be documented.

 - **Symptom:** Minimally shaking wires on the Arduino Mega shield would cause the `serialctl` to noticeable lag with joystick input.

  * **Issue:** Wires that had poor connection would lose contact when minimally moved around.

  * **Solution:** Resolder wires.

  * **Future:** Ensure that wires are soldered to the board so that moving the wire moves *with* the board not *through* the board. Use the multimeter to ensure continuity.