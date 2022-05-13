Put report stuff here

Setting up interrupt for speed sensor:

attachInterrupt(digitalPinToInterrupt(0), rotationCount , FALLING);

This is the recommended way to set up an interrupt on Arduino. When choosing a pin for the sensor, you have to make sure the pin supports interrupts. Luckily the Leonardo has many pins that support interrupts. The method rotationCount is setup which is what is run to handle the interrupt routine. Falling is what part of the signal do you want to run the routine. The other options include Rising and Change.

This setup will allow you to run the code while also keeping track of the rotation of the wheel without having to resort to polling the sensor. After you have this setup, you can then use the rotation count to calculate a speed at a given time.