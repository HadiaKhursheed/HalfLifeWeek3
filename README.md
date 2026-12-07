# Musical Astronaut 
In this project I am making an Astronaut toy musical by giving it musical tunes, face using oled display, wleds for extra party vibes. It is small enough to be kept on my desk. \
For this I designed a Printed Circuit Board that will connect different components of the project togther easily. \

<img width="512" height="616" alt="wk3" src="https://github.com/user-attachments/assets/c0031bca-8273-4d4d-97c0-797f26415ae5" />




<img width="317" height="257" alt="Screenshot 2026-10-23 095128" src="https://github.com/user-attachments/assets/3896ce81-f188-4a49-af88-98fb40ba1484" />


<img width="550" height="450" alt="astro_circuit" src="https://github.com/user-attachments/assets/817afb4f-83e1-4919-bc92-90a5e373c519" />


Changes in the PCB schematic & board look as the AMS Chip was not available. I will use AMS1117 stepdown 3.3V module. 


<img width="1023" height="557" alt="schematic" src="https://github.com/user-attachments/assets/6f2d7731-9ea1-41c2-9d24-c9be74ed3aef" />


<img width="831" height="622" alt="pcb board" src="https://github.com/user-attachments/assets/2207b9c1-8857-4beb-b771-6848322e2c8a" />



# BOM

| Part | What it's for | Qty | Unit | Total | 
| --- | --- | --- | --- | --- | 
| [TM1637 IC](https://www.sunrom.com/p/tm1637-soic20-led-display-and-keypad-driver-ic) | on board led controller on the pcb board | 1 | $0.31 | $0.31 |
| [Leds](https://www.sunrom.com/p/red-led-3mm) | To make led segments on the pcb board | 30 | $0.04 | $1.20 | 
| [Resistor](https://www.sunrom.com/p/0r5-1-1206-smd-shunt-resistor-05-ohms-0125w-18w) | to protect the on board ic when powered on | 2 | $0.04 | $0.08 | 
| [Capacitor](https://www.sunrom.com/p/10uf-106-smd-50v-x7r-1206) | to protect the onboard ic from power surges | 2 | $0.03 | $0.06 | 
| [ESP32-C3 Development Board](https://robu.in/product/esp32-c3-development-board-with-soldering/) | microcontroller board | 1 | $3.00 | $3.00 | 
| [Jumper wires](https://robu.in/product/male-to-female-jumper-wires-40-pin-40cm/) | to connect pcb pins to esp32 pins | 1 | $1.02 | $1.02 | 
| [Printed Circuit Board](https://robu.in/product/online-pcb-manufacturing-service/) | to connect buzzer, oled to esp board | 1 | $9.00 | $9.00 | 
| **Parts subtotal** | — | — | — | **$17.87** | 
| **Tax & shipping** | — | — | — | **$9.00** | 
| **Total** | — | — | — | **$26.87** | 

