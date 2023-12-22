# User Data Structure for IONA v2 firmware
## Overall Structure
```c
struct flash_data {
  uint8_t magic[4];    // { 'I', 'O', 'N', 'C' }
  uint8_t version;     // 1
  uint8_t padding[5];
  struct setting[6];   // Holds 6 settings of 169B data
};
```

## Setting Structure
```c
struct setting {
  uint8_t core[3];
  uint8_t analog_map[12];
  uint8_t digital_map[128];
  uint8_t rapid_fire[26];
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
|3|`namco ltd.;TSS-I/O;Ver2.02;JPN,GUN-EXTENTION,MP07-IONA-US,v2.00`|
|4-7|(reserved)|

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
|0|0 (unspecified == 8-bits)|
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
Following assignment is an example for a PS controller, and actual assignment may depend on each controller.
|Index|Assignment|
|-|-|
|0|Left Stick Axis X|
|1|Left Stick Axis Y|
|2|Right Stick Axis X|
|3|Right Stick Axis Y|
|4|L2 Trigger|
|5|R2 Trigger|

### Map
```
+-----+-----+-----+-----+-----+-----+-----+-----+
|  7  |  6  |  5  |  4  |  3  |  2  |  1  |  0  |
+-----+-----+-----+-----+-----+-----+-----+-----+
|       Assignment Type | Pol.| Assignment Index|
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
|5-15|(reserved)|

#### Pol.
|Value(1-bit)|Polarity|
|-|-|
|0|Same|
|1|Reversed|

#### Assignment Index
Index for each type is limited in a range from 0 to declared maximum counts - 1.
If the analog input is assigned to the digital lever, index 0 and 1 are used for X and Y for the player, and 2 and 3 are used for X and Y for the other player.

## Digital Map Setting
### Structure
```
struct digital_map {
  struct jvs_data p1_map[16];
  struct jvs_data p2_map[16];
};
```
Player 1 and 2 can handle 16 digital inputs for each.
Following assignment is an example for a PS controller, and actual assignment may depend on each controller.
|Index|Assignment|
|-|-|
|0|Up|
|1|Down|
|2|Left|
|3|Right|
|4|□|
|5|×|
|6|○|
|7|△|
|8|L1|
|9|R1|
|10|L2|
|11|R2|
|12|SHARE|
|13|OPTION|
|14|L3|
|15|R3|

### Map
```
struct jvs_data {
  uint8_t data[4];
};
```
Each button can be mapped to any bit of the JVS raw switch table.
The standard table follows. The table depends on JVS title, and you can find other tables [here](https://github.com/toyoshim/iona/wiki/Compatibility-Information).
Multiple bits can be assigned.

```
+-------------+-----+-----+-----+-----+-----+-----+-----+-----+
| Byte Offset |  7  |  6  |  5  |  4  |  3  |  2  |  1  |  0  |
+-------------+-----+-----+-----+-----+-----+-----+-----+-----+
|     +0 (1P) |Start|Srvc |Up   |Down |Left |Right|Btn 1|Btn 2|
|     +1 (1P) |Btn 3|Btn 4|Btn 5|Btn 6|Btn 7|Btn 8|Btn 9|Btn10|
|     +2 (2P) |Start|Srvc |Up   |Down |Left |Right|Btn 1|Btn 2|
|     +3 (2P) |Btn 3|Btn 4|Btn 5|Btn 6|Btn 7|Btn 8|Btn 9|Btn10|
+-------------+-----+-----+-----+-----+-----+-----+-----+-----+
```

## Rapid Fire Setting
### Structure
```
struct rapid_fire {
  uint8_t 1p_map[6];
  uint8_t 2p_map[6];
  struct {
    uint8_t pattern;
    uint8_t width;
  } sequence[7];
};
```

### Map
```
+-------------+-----+-----+-----+-----+-----+-----+-----+-----+
| Byte Offset |  7  |  6  |  5  |  4  |  3  |  2  |  1  |  0  |
+-------------+-----+-----+-----+-----+-----+-----+-----+-----+
|          +0 |  Button 1 Sequence No.|  Button 2 Sequence No.|
|          +1 |  Button 3 Sequence No.|  Button 4 Sequence No.|
|          +2 |  Button 5 Sequence No.|  Button 6 Sequence No.|
|          +3 |  Button 7 Sequence No.|  Button 8 Sequence No.|
|          +4 |  Button 9 Sequence No.| Button 10 Sequence No.|
|          +5 | Button 11 Sequence No.| Button 12 Sequence No.|
+-------------+-----+-----+-----+-----+-----+-----+-----+-----+
```

### Sequence
Sequence No. 0 is mapped to a special sequence, no rapid fire.
Other sequence from No. 1 to No. 7 are defined in the following struct.
No. 8 and No. 9 are assigned to a special use, shift gear simulation, gear up and down.
It internally increase or decrease the shift gear number, and output dedicated button combinations to simulate shift gear output.
Currently the output is optimized for Wangan Midnight, but will be updated per requests.

```
+-------------+-----+-----+-----+-----+-----+-----+-----+-----+
| Byte Offset |  7  |  6  |  5  |  4  |  3  |  2  |  1  |  0  |
+-------------+-----+-----+-----+-----+-----+-----+-----+-----+
| +0 (Pattern)| SQ7 | SQ6 | SQ5 | SQ4 | SQ3 | SQ2 | SQ1 | SQ0 |
| +1 (Width)  | Inv |            (reserved) |Pattern Length-1 |
+-------------+-----+-----+-----+-----+-----+-----+-----+-----+
```
Each button input will be masked with SQ0 in the first frame, SQ1 in the next frame, and so on, then the pattern constructs a loop within the specified pattern length. For instance, if `Pattern Length - 1` is N, the next to SQN will be SQ0.
If Inv is set to 1, the final button state will be inverted. E.g. SQ[7:0] == 0 results in the button is always virtually pressed.