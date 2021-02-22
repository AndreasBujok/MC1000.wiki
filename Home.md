# MC1000

__Table of content__

- [System](#system)
- [Hardware](#hw)
- [Mainboard](#pcb)
- [Keyboard](#kbd)
- [Assembler](#tasm32)
- [UltraEdit](#ue)
- [GPIO](#gpio)


## System<a id="system"></a>

The MC1000 is an letter shoot or pneumatic delivery (german "Rohrpost") on a Intel 8039 CPU. The **MC1000** are developed and destributed from 1982 until end of the 80th.

These repository will be stay for all homebrew software for these PCB like an Arduino. 

[Top](#system)

## Hardware<a id="hw"></a>
- [INTEL 8039](https://github.com/AndreasBujok/MC1000/tree/master/Datasheet/8039/INTEL_8048.pdf) 8bit CPU
- [INTEL 8251](https://github.com/AndreasBujok/MC1000/tree/master/Datasheet/8251/intel_8251.pdf) UART
- [INTEL 8279](https://github.com/AndreasBujok/MC1000/tree/master/Datasheet/INTEL_8279.pdf) Keyboard/Display Interface
- 2 x [INTEL 8243](https://github.com/AndreasBujok/MC1000/tree/master/Datasheet/8243/INTEL_8243.pdf) Input/Output Expander
- Program on 2716/2732 EPROM
- Program memory extendible to additional 2716/2732 EPROM
- 4 digit 7 segment Display
- 12 keys Keyboard (0-9,*,#)
- 20 GPIO Input ports by opto-isolator
- 17 GPIO output ports by opto-isolator

[Top](#system)

## Mainboard<a id="pcb"></a>
![PCB](image/MC1000_PCB.jpg "Mainboard")

[Top](#system)

## Keyboard<a id="kbd"></a>
![KEYBOARD](image/MC1000_KBD.jpg "Keyboard")

[Top](#system)

## Assembler<a id="tasm32"></a>
As Assembler i provide the [TASM](https://github.com/AndreasBujok/MC1000/tree/master/TASM32) for the 8039 uC.
I also provide the [dasm](https://github.com/AndreasBujok/MC1000/tree/master/dasm) (crossplatform) as second source.

I prefer the **TASM** (under Windows) and therefore all the ***.src** files are developed with the TASM syntax, because i got additional an ***.lst** listfile (could not find HowTo with dasm).

## Environment variables ##
1. Append the path where the TASM executable located to the system **PATH** variable.
2. Create a new system variable **TASMTABS** with the path for the TASM *.tab files 

See: [TASM Manual](https://github.com/AndreasBujok/MC1000/tree/master/TASM32/TASMMAN.HTM#ENVIRONMENT_VARIABLES)

## Execute ##
For execute the TASM, use the **go.bat** batchfile.

**Syntax:** go.bat <*sourcefile*>


![KEYBOARD](image/tasm32.jpg "tasm")

[Top](#system)

## UltraEdit<a id="ue"></a>
If you use UltraEdit as Texteditor for assembling, you can import the [8039wordfile.txt](https://github.com/AndreasBujok/MC1000/tree/master/UltraEdit-32) for Syntax highlighting.

[Top](#system)

## GPIO<a id="gpio"></a>

[Top](#system)

| IC | GPIO | Direction | Homebrew | Origin | Connector                           | Remark                                    |
| :--- | :------- | ---- | :------------------------------------------- | -------------------------------------------- | :------------------------------------------- | -------------------------------------------- |
| uC 8039 | P10  | Bidirectional | SDA | 2114-A8 | X44:15 | A8 RAM Expansion Board |
| uC 8039   | P11  | Bidirectional | SCL | 2114-A9 | X44:16 | A9 RAM Expansion Board |
| uC 8039   | P12  |Bidirectional|          |      | X44:21 | RAM Expansion Board |
| uC 8039   | P13  |Output| C/D | C/D | X44:35 | Command/Data all IO |
| uC 8039   | P14  | Output | IO_Reset | IO_Reset | X44:34 | Reset all IO |
| uC 8039   | P15  | Output | CS 8279 | CS 8279 |                                              | CS Keyboard Mainboard |
| uC 8039   | P16  | Output | CS 8251 | CS 8251 |                                              | CS UART Mainboard |
| uC 8039   | P17  |Output|          | CS 8251 | X44:36 | CS UART Expansion Board |
|  |  | | | | | |
| uC 8039   | P20  |Bidirectional| A0 8243 | A0 8243 |  | Adress/Control bit 8243 |
| uC 8039   | P21  |Bidirectional| A1 8243 | A1 8243 |  | Adress/Control bit 8243 |
| uC 8039   | P22  |Bidirectional| A2 8243 | A2 8243 |  | Adress/Control bit 8243 |
| uC 8039   | P23  |Bidirectional| A3 8243 / D35-A11 | A3 8243 |  | Adress/Control bit 8243 & A11 EPROM 2732/2716 #1 |
| uC 8039   | P24  |Output| /CS D35/D36 | /CS D35/D36 |  | /CS EPROM 2732/2716 #1 & /CS EPROM 2732/2716 #2 |
| uC 8039   | P25  |Output| D36-A11 | D36-A11 |  | A11 EPROM 2732/2716 #2 |
| uC 8039   | P26  |Output| /CS 8243 | /CS 8243 |  | CS Portexpander D10 & D11 |
| uC 8039   | P27  |Output| Watchdog | Watchdog |  | Must be triggered at least within 3 seconds. |
|  |  |  |  | |  |  |
|  D11_-_8243  | P40  | Input |          |      |                                              |                                              |
|  D11-8243  | P41  | Input |          |      |                                              |                                              |
|  D11-8243  | P42  | Input |          |      |                                              |                                              |
|  D11-8243  | P43  | Input |          |      |                                              |                                              |
|  D11-8243  | P50  | Output |          |      |                                              |                                              |
|  D11-8243  | P51  | Output |          |      |                                              |                                              |
|  D11-8243  | P52  | Output |          |      |                                              |                                              |
|  D11-8243  | P53  | Output |          |      |                                              |                                              |
|  D11-8243  | P60  | Output |          |      |                                              |                                              |
|  D11-8243  | P61  | Output |          |      |                                              |                                              |
|  D11-8243  | P62  | Output |          |      |                                              |                                              |
|  D11-8243  | P63  | Output |          |      |                                              |                                              |
|  D11-8243  | P70  | Output |          |      |                                              |                                              |
|  D11-8243  | P71  | Output |          |      |                                              |                                              |
|  D11-8243  | P72  | Output |          |      |                                              |                                              |
|  D11-8243  | P73  | Output |          |      |                                              |                                              |
|  |  |  |  | |  |  |
|  D10-8243  | P40  | Input |          |      |                                              |                                              |
|  D10-8243  | P41  | Input |          |      |                                              |                                              |
|  D10-8243  | P42  | Input |          |      |                                              |                                              |
|  D10-8243  | P43  | Input |          |      |                                              |                                              |
|  D10-8243  | P50  | Input |          |      |                                              |                                              |
|  D10-8243  | P51  | Input |          |      |                                              |                                              |
|  D10-8243  | P52  | Input |          |      |                                              |                                              |
|  D10-8243  | P53  | Input |          |      |                                              |                                              |
|  D10-8243  | P60  | Output |          |      |                                              |                                              |
|  D10-8243  | P61  | Output |          |      |                                              |                                              |
|  D10-8243  | P62  | Output |          |      |                                              |                                              |
|  D10-8243  | P63  | Output |          |      |                                              |                                              |
|  D10-8243  | P70  | Output |          |      |                                              |                                              |
|  D10-8243  | P71  | Output |          |      |                                              |                                              |
|  D10-8243  | P72  | Output |          |      |                                              |                                              |
|  D10-8243  | P73  | Output |          |      |                                              |                                              |
|  |  |  |  | |  |  |
