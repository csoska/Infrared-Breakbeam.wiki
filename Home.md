# Infrared Break Beam Count and Tweet System
For this project, we need to look at exactly what we are looking at. There are 2 parts. One has 2 wires (IR LED) and the other has 3 wires (IR Receiver). The red wire on both is power (3.3 or 5 volts; range is increased with more power). The yellow/white/etc. on the receiver is a digital out. Using 5 volts, the LED and Receiver can be up to 10 inches apart. 
![IR Breakbeams](https://lh3.googleusercontent.com/z7YUaFPDnSzHM-3iBumOzLqJorY0TiyTOFP1Oa1yb_5s5ItmmsZX9TBcsXlvJ4QP0dusdFSDLIUk0yg=w1920-h948-rw)
# Wiring the Board/Pi
This is actually quite simple to do with one pair of breakbeams, but my project uses 2 pairs. Regardless, run a wire to the breadboard's power rail from one of the Raspberry Pi's 5 volt pinout. Do the same for a ground pin. Next, pick two GPIO pins to receive the digital output of the break beams. I chose 8 and 10, but this does not matter. Just be sure to adjust your code accordingly. I used a bus cable to make the Pi connections neater and easier to see. 

![Pi Wiring](https://lh3.googleusercontent.com/WHimsoEetLgivBBqgb4rjD0kQvR9zHqRj-frY2B8njuW_b8YLRNvieAee3I3qyZJb0DhPm_KnWXIFvU=w1920-h887-rw)

On the breadboard itself, simple plug the red wires into the power channel on which you are running the 5 volt connection from the Pi. The black wires can go to the corresponding grounding channel. The Digital read wires can go anywhere; just be sure the GPIO 8 and 10 wires are on the same row on the breadboard. 

![Breadboard wiring](https://lh4.googleusercontent.com/49YaoEbtgxPDRxtasd12TE6Ca8ipnLKmOOEuUDZHH-AYPmsoTI4syk-OB55_8-zujR4Vcca1xqJdUHI=w1920-h887-rw)

# Getting Twitter API credentials
This is well documented: http://stackoverflow.com/questions/1808855/getting-new-twitter-api-consumer-and-secret-keys

From this, you need:
consumer_key        = 'xxxxxxxxxxxxxx'
consumer_secret     = 'xxxxxxxxxxxxxxxxxxxx'
access_token        = 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'
access_token_secret = 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'

# Programming the Raspberry Pi
`from threading import Thread, Event
import datetime
import RPi.GPIO as GPIO
import time
import sys
import tweepy, time
auth = tweepy.OAuthHandler('6jj33wAEIhdQGLazNeWunjez8', 'dgNUJbzBEVfhr8ShGPeJRK4ecNlKXRKLtzx48y2agjynrBealh')
auth.set_access_token('166842701-iV01OtWPDkjQybnZuEIf1GWp0vc5fI71lz7LOfB2', 'FC7DpSxVuU7uKN2E0BE8G0rrz4h4I6NtDanxI3VOMLHas')
api = tweepy.API(auth)
GPIO.setmode(GPIO.BOARD)
GPIO.setwarnings(False)
GPIO.setup(8, GPIO.IN,
pull_up_down=GPIO.PUD_UP)
GPIO.setup(10, GPIO.IN,
pull_up_down=GPIO.PUD_UP)

event = Event()

counter1 = 0
counter2 = 0
    
def route1():
    global counter1
    current = True
    old = True

    while True:
        if event.is_set():
            return
        current = GPIO.input(8) 
        if current == True and old == False:
            counter1 += 1
            print ("Counter 1: {}".format(counter1))
            
        old = current
        
        if counter1 == 20:
            event.set()
            return
        #time.sleep(.005)

def route2():
    global counter2
    current = True
    old = True

    while True:
        if event.is_set():
            return
        current = GPIO.input(10) 
        if current == True and old == False:
            counter2 += 1
            print ("Counter 2: {}".format(counter2))

        old = current
        
        if counter2 == 3:
            event.set()
            return
        #time.sleep(.005)

def  main():
    while True:
        run()
        

def run():
    global counter1
    global counter2

    t1 = Thread(target=route1)
    t2 = Thread(target=route2)

    t1.start()
    t2.start()

    event.wait()

    print("Route 1: {},  Route 2: {}".format(counter1, counter2))


    if counter1 > counter2:
        tweet = ("Take Route 885")
    elif counter2 > counter1:
        tweet = ("Take Streets Run Road")
    else:
        tweet = ("Both routes the same")
    
    now = str(datetime.datetime.now())
    tweet = now+" "+tweet
    print(tweet)
    print("tweeting")
    api.update_status(tweet.strip())
    time.sleep(1)
    event.clear()

if __name__ == "__main__":
    main()
    
`




