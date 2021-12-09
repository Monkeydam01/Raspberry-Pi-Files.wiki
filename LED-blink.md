# LED blink - Tutorial

![](https://pipe.miroware.io/61a64415fb41a743fb85e6d7/1.png)

## 1. At first start the Thonny Python IDE

***
### 2. Now you have to import some packages, which are not included in Python by default.

    import RPi.GPIO as GPIO 

    import time             

***

### 3. Now you can define the LED pin with the name led. The pin may differ depending on the connection, so it is best to enter "raspberry pi x pin assignment" in Goggle.
    led = 14

***

### 4. Now we have to define some things:
    GPIO.setmode(GPIO.BCM)

    GPIO.setup(led, GPIO.OUT)
***
### 5. To make the LED blink permanently, we have to add a repetition loop.
    while.True:
***

### 6. Then we must first switch on the LED.

    GPIO.output(led, GPIO.HIGH)

***

### 7. Then we wait 1 second.
    time.sleep(1)


***

### 8.And the we turn it off
    GPIO.output(led, GPIO.LOW)


***

### 9. In the end we wait again 1 second.
    time.sleep(1)


***


# READY! [Here is the full code!](https://github.com/Monkeydam01/Raspberry-Pi-Files/blob/main/GPIO%20Projects/LED/led-blink.py)