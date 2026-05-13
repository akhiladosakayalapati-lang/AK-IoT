# AK-IoT
import time

# Simulated LED pin (use GPIO if Raspberry Pi)
led_state = False

while True:
    led_state = not led_state
    if led_state:
        print("LED ON")
    else:
        print("LED OFF")
    
    time.sleep(1)
