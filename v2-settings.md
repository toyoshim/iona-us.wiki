# User Data Structure for IONA v2 firmware (Plan)
## Overall Structure
```c
struct flash_data {
  uint8_t magic[4];         // { 'I', 'O', 'N', 'C' }
  uint8_t version;          // 1
  uint8_t padding[3];       // { 0, 0, 0 }
  uint8_t setting[8][127];  // Holds 8 settings of 127B data
};
```

## Setting Structure
```c
struct setting {
  uint8_t core[3];
  uint8_t analog_map[12];
  uint8_t digital_map[96];
  uint8_t rapid_fire[16];
};
```

## Core Setting
### Structure
```
+-------------+-----+-----+-----+-----+-----+-----+-----+-----+
| Byte Offset |  7  |  6  |  5  |  4  |  3  |  2  |  1  |  0  |
+-------------+-----+-----+-----+-----+-----+-----+-----+-----+
|          +0 |   JVS Device ID |  Analog Input # | ... Width |
|          +1 |  Rotary Input # |   Screen Pos. # | ... Width |
|          +2 |  A. Out # | Chr Disp. W x H | Dash| Sgn | Rsv |
+-------------+-----+-----+-----+-----+-----+-----+-----+-----+
```
### Fields
#### JVS Device ID
|Value (3bit)| ID (`2.00` will be replaced with the actual firmware version)|
|-|-|
|0|`SEGA ENTERPRISES,LTD.compat;MP07-IONA-US;ver2.00`|
|1|`namco ltd.;JYU-PCB;compat Ver2.00;MP07-IONA-US,2Coins 2Guns`|
|2|`namco ltd.;NA-JV;Ver4.00;JPN,Multipurpose.,MP07-IONA-US,v2.00`|
|3-7|(reserved)|

### Analog Input \#
|Value (3bit)|Analog Input Count(s)|
|-|-|
|0|N/A|
|1|2 inputs|
|2|4 inputs|
|3|6 inputs|
|4|8 inputs|
|5-7|(reserved)|

### Analog Input Width
|Value (2bit)|Analog Input Data Width|
|-|-|
|0|0 (unspecified)|
|1|16-bits|
|2-3|(reserved)|

### Rotary Input \#
|Value (3bit)|Rotary Input Count(s)|
|-|-|
|0|N/A|
|1|2 inputs|
|2-7|(reserved)|

### Screen Pos. \#
|Value (3bit)|Screen Position Input Count(s)|
|-|-|
|0|N/A|
|1|1 X/Y pair|
|2|2 X/Y pairs|
|3-7|(reserved)|

### Screen Pos. Width
|Value (2bit)|Screen Position Input Data Width|
|-|-|
|0|10-bits|
|1|16-bits|
|2-3|(reserved)|

### A.Out \#
|Value (2bit)|Analog Output Count(s) - dummy|
|-|-|
|0|N/A|
|1|2 channels|
|2-3|(reserved)|

### Chr Disp. W x H (3)
|Value (3bit)|Character Display Width x Height - dummy|
|-|-|
|0|N/A|
|1|16 x 1|
|2-7|(reserved)|

### Dash
|Value (1bit)|JVS Dash Support|
|-|-|
|0|Disable|
|1|Enable|

### Sgn
|Value (1bit)|JVS Signal Adjustment|
|-|-|
|0|Disable|
|1|Enable|

### Rsv
|Value (1bit)|Reserved|
|-|-|
|0-1|(reserved)|

## Analog Map Setting
### Structure
```
struct analog_map {
  uint8_t p1_map[6];
  uint8_t p2_map[6];
};
```
Player 1 and 2 can handle 6 analog inputs for each.
Following assignment is an example for an Xbox controller, but actual assignment may depend on each controller.
|Index|Assignment|
|-|-|
|0|Left Stick X|
|1|Left Stick Y|
|2|Right Stick X|
|3|Right Stick Y|
|4|Left Trigger|
|5|Right Trigger|

### Map
```
+-----+-----+-----+-----+-----+-----+-----+-----+
|  7  |  6  |  5  |  4  |  3  |  2  |  1  |  0  |
+-----+-----+-----+-----+-----+-----+-----+-----+
|       Assignment Type |      Assignment Index |
+-----+-----+-----+-----+-----+-----+-----+-----+
```
#### Assignment Type
|Value(4-bits)|Assignment Type|
|-|-|
|0|No Assignment|
|1|Digital X/Y Lever|
|2|Analog Input|
|3|Rotary Input|
|4|Screen Position Input|
|5-7|(reserved)|

#### Assignment Index
Index for each type is limited in a range from 0 to declared maximum counts - 1.
If the analog input is assigned to the digital lever, index 0 is used for X, and index 1 is used for Y.

## Digital Map
## Rapid Fire