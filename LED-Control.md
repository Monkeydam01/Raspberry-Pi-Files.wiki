# LED Control - Tutorial

![](https://pipe.miroware.io/61a64415fb41a743fb85e6d7/1.png)

## 1. At first start the Thonny Python IDE

***
### 2. Now you have to import some packages, which are not included in Python by default.

    import RPi.GPIO as GPIO 
    import time
***
### 3. Now we have to define some things (led and an empty worth)
    led = 14
    sol = 0
***
### 4. Define the GPIO and led
    GPIO.setmode(GPIO.BCM)
    GPIO.setup(led, GPIO.OUT)
***
### 5. To make the program run permanently, we have to add a repetition loop.
    while.True:
***
### 6. Shut down the led
    GPIO.output(led, GPIO.LOW)
***
### 7. Print "Welcome to the LED!"
    print("Welcome to the LED!")
***
### 8. We define the input as "imput"
    imput = input("What do you want to do? (on/off)")
***
### 9. If the input is on
    if(imput == "on"):
        if(sol == 0):
            GPIO.output(led, GPIO.HIGH)
            sol = 1
        
        else:
            print("The LED is already on!")
***
### 10. If the input is off
    elif(imput == "off"):
        if(sol == 1):
            GPIO.output(led, GPIO.LOW)
            sol = 0
            
        else:
            print("The LED is already off!")
***
### 11. Unique input
     else:
        print("ERROR")
***

# READY! [Here is the full code!](https://github.com/Monkeydam01/Raspberry-Pi-Files/blob/main/GPIO%20Projects/LED/led-blink-control.py)