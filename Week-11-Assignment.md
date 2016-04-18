# Rating Scale Code Plan

https://github.com/VirgilioSamoIII/MTEC2250/blob/master/Rating_Scale_Code_Plan.ino

## LED, Button, and Heart Rate Relationship

In a normal setting, a human's heart rate at rest should be at least 60-100 beats a minute. For this case, for the rating scale from 1 to 10, 5 is considered a balanced human being. The user holds down a button for one full minute and the LEDs will light up based on heart rate. Because everyone is different, the heart rate will be set at a 10 beat range for each rating number. Your pulse on your wrist will be used for this process.

Example

* If (pressing == true && pulse >= 55 && pulse <= 65)
{

     digitalWrite(LED1, High); 

     In short, 5 LEDs out of 10 will light up and will remain lit until the user releases the button. 

}

### Components
* Button
* Heart Rate Monitor
* LED
* Microview

### Pseudocode

* Read button
    * Increase counter for every pulse recorded by Heart Rate Monitor.
         * LEDs will light up after one minute based on number of pulses and displays rating number on microview.
         * Microview will display an emotion based on current human condition.  