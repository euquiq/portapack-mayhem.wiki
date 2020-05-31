_Note: This is a neofite inspection (by someone which is NOT familiar with HackRF's processor and other ICs) which can be erroneous, and please if so, feel free to add and correct into the following text._

# Original HackRF code
The **original HackRF** code can be found at `/hackrf`

## Portapack (including Chaos - Mayhem extensions) code
The rest of the code, including the **portapack** and **chaos** / **mayhem** additions can be found at path `/firmware`

The portapack <--> HackRF interface functions are located in `/firmware/baseband`

There is an underlying OS framework, the **CHIBIOS/RT**, which is located at `/firmware/chibios` for the abstract functionality, and `/firmware/chibios-portapack` for the specific portapack board hardware drivers and configurations.

## Application folder

The portapack application software, can be found at `/firmware/application`

User interface: `/firmware/application/ui`

Apps (options in each menu): `/firmware/application/apps`

IC / hardware components interface: `/firmware/application/hw`

Common protocols functionality: `/firmware/application/protocols`



