# Power Supply
## High Voltage (HV) power supply
HV power supply has 3 main controls:
* Power ON/OFF
* 10<sup>3</sup> V adjustment
* Fine adjustment

To operate the power supply set 10<sup>3</sup> V adjustment to 1 and then operate the fine adjustment up to 900 V.

Is possible to check the voltage and current absorption on the display.

## Programmable HV driver
Photomultipliers (PMTs) feeding voltage is provided by programmable HV driver and it can be adjusted in a certain range around the voltage provided by the HV power supply. Regulation is performed using the controller.

### HV regulation
1. Turn on the Programmable HV driver, the controller should show this message:
   ```
   CAEN A-119A 2.3
    Roll to Select
   ```
2. Press "ROLL",  the controller will show this message:
   ```
   CAEN A-119A 2.3
   SY 170
   ```
3. Press "#" to confirm, the controller will show this message:
   ```
   Cr.Ch s/C   Set 
   SY 170 V    Read
   ```

4. Press "ENTER" and edit the crate number, "#" to confirm

5. Use "#" to navigate to next parameter

6. Press "ENTER" and edit the channel number, "#" to confirm, the controller will show:
   a. voltage set in the 1<sup>st</sup> line
   b. voltage status in the 2<sup>nd</sup> line

7. Use "#" to navigate trough parameters and confirm, "ENTER" to enable editing

8. Set the desired voltage and wait for driver response

# Electronic chain

![Electronic chain](https://drive.google.com/file/d/14D0U9l8m0Tx3ByAHBHebaJHpohW9IFsL/view?usp=sharing)

Analog signals from PMTs are amplified and doubled into two different lines.

Signals of line 1 pass through a low threshold discriminator (LTD) that performs another split.

Signals of line 1a are added together (**preche` non sono sincronizzate?**), if the resulting signal exceeds a certain threshold the dual timer engages the TDC start and the ADC gate.

Signals of line 1b drive the 8 ch TDC stop.

Signals of line 2 are ADC synchronized and sent in ADC input.