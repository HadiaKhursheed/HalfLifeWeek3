# Musical Astronaut 
In this project I am making an Astronaut toy musical by giving it musical tunes, face using oled display, wleds for extra party vibes. It is small enough to be kept on my desk. \
For this I designed a Printed Circuit Board that will connect different components of the project together easily. \

<img width="412" height="516" alt="idea" src="https://github.com/user-attachments/assets/c0031bca-8273-4d4d-97c0-797f26415ae5" />


# Components Used
1. **Oled display**-> for astronaut's facial expressions
2. **Esp8266**-> works as a brain of the project (also called esp12e when using its compact chip)
3. **Passive buzzer**-> used to make different tunes
4. **WS2812B leds**-> to glow in different colors while tune plays
5. **PCB**-> that holds esp8266 chip in place 

# Astronaut's Controls
1. It will be controlled through website on our phone.
2. We can connect to website AP network Esp8266 makes(just like connecting to someone's Wi-Fi)
3. Website will contain Piano that a user can play buzzer tunes
4. WS2812b LED lights will glow in different colors when tunes are playing
5. I will be adding auto tunes modes, etc. when the basic test code works on hardware

<img width="436" height="606" alt="control-webpage" src="https://github.com/user-attachments/assets/b0343ba7-b962-4397-9660-297e8390bedb" />





<img width="317" height="257" alt="Screenshot 2026-10-23 095128" src="https://github.com/user-attachments/assets/3896ce81-f188-4a49-af88-98fb40ba1484" />


<img width="550" height="450" alt="astro_circuit" src="https://github.com/user-attachments/assets/817afb4f-83e1-4919-bc92-90a5e373c519" />


Changes in the PCB schematic & board look as the AMS Chip was not available. I will use AMS1117 stepdown 3.3V module. 
# How PCB will work?
5volts supply will be provided to the PCB from AMS1117 input. \
AMS1117 converts 5Volts to stable 3.3volts for ESP12E as it requires 3.3volts. \
When ESP12E gets power it works with OLED, Buzzer & LED lights easily. \
If any of these three component require 5V or 3.3V I have given them seperate rail to connect from.



<img width="723" height="357" alt="schematic" src="https://github.com/user-attachments/assets/6f2d7731-9ea1-41c2-9d24-c9be74ed3aef" />


<img width="531" height="352" alt="pcb board" src="https://github.com/user-attachments/assets/2207b9c1-8857-4beb-b771-6848322e2c8a" />



# BOM

| Part | Qty | Unit | Total | 
| --- | --- | --- | --- | 
| [Printed Circuit Board](https://robu.in/product/online-pcb-manufacturing-service/) | 1 | $9.00 | $9.00 | 
| [ESP12E board](https://robu.in/product/esp-12e/) | 1 | $3.57 | $3.57 | 
| [2.54mm 40-Pins Male Berg Strip Connector](https://makerbazar.in/products/berg-strip-40-pins) | 1 | $0.27 | $0.27 | 
| [AMS1117 Step-Down Power Supply Module](https://makerbazar.in/products/ams1117-step-down-power-supply-module) | 1 | $0.20 | $0.20 | 
| [5V Passive Buzzer](https://robu.in/product/1-month-warranty-1248/) | 1 | $0.05 | $0.05 | 
| [0.96inch 128x64 OLED Display Module](https://makerbazar.in/products/0-96-inch-128x64-oled-display-module?variant=47397087412464) | 1 | $2.04 | $2.04 | 
| [WS2812B RGB LED](https://makerbazar.in/products/ws2812b-5050-rgb-led-lamp-panel-module?variant=48251035189488) | 6 | $0.26 | $1.56 | 
| **Parts subtotal** | — | — | **$16.69** | 
| **Tax & shipping** | — | — | **$5.00** | 
| **Total** | — | — | **$21.69** | 






