# User Data Structure for IONA v2 firmware (Plan)
## Overall Structure
```c
struct flash_data {
  uint8_t magic[4];    // { 'I', 'O', 'N', 'C' }
  uint8_t version;     // 1
  uint8_t padding[3];  // { 0, 0, 0 }
  struct setting {
    // 127B setting
  } settings[8];       // Holds 8 settings
};
```

## Setting Structure
```c
struct setting {
  struct core {
    // 3B
  };
  struct analog_map {
    // 12B
  };
  struct digital_map {
    // 96B
  };
  struct rapid_fire {
    // 16B
  };
};
```
