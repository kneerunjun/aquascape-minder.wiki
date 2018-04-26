#### setting up more than one channels is indeed handy


This quick guide helps us understand how we can set channels all at once in one function scoop.
Now think of each of cron job triggers as a time in a day when we want to change the state of multiple gpio pins all at once if at all the state is not changed. So instead of managing each state separately we can call all the pins int he order they were setup.

[Setting up more than one channels on your RPi](https://sourceforge.net/p/raspberry-gpio-python/wiki/BasicUsage/)

```python
import RPi.GPIO as GPIO
GPIO.setmode(GPIO.BCM)
mode = GPIO.getmode() # Im getting 11 when I print the mode
GPIO.setwarnings(False)
chan_list = [40,38,37,36] # you can have as many channels as you want
GPIO.setup(chan_list, GPIO.OUT, initial=GPIO.LOW)
GPIO.output(chan_list, GPIO.LOW) #sets all the channels to low condition
# sets all the channels in the order as specified in the list and the arguments here
# this is what is critical to our idea of handling state in bulk
GPIO.output(chan_list, (GPIO.HIGH, GPIO.LOW, GPIO.LOW, GPIO.HIGH))
```


[Rising and falling edge detection in GPIO](https://makezine.com/projects/tutorial-raspberry-pi-gpio-pins-and-python/)
