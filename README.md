# Prj2_EventTrigger - Real-Time Multi-Threaded Event System

## Overview
A real-time embedded system project for Raspberry Pi 4 that demonstrates event-driven multithreading with hardware peripherals. The system uses POSIX threads with real-time priorities, POSIX timers, and condition variables to coordinate multiple tasks including LED blinking, OLED display updates, and DS3231 RTC time reading.

## Features
- **Multi-threaded Architecture**: Four concurrent tasks with real-time scheduling
- **Event-Driven Design**: Uses condition variables and eventfd for inter-thread communication
- **Hardware Integration**:
  - DS3231 Real-Time Clock (RTC) via I2C
  - SSD1306 OLED Display (128x64) via I2C
  - GPIO-controlled LEDs on pins 12 and 16
- **Real-Time Scheduling**: SCHED_FIFO policy with configurable priorities
- **POSIX Timers**: Three independent timers for periodic task triggering

## Hardware Requirements
- **Raspberry Pi 4**
- **DS3231 RTC Module** (I2C)
- **SSD1306 OLED Display** (128x64, I2C)
- **LEDs** connected to GPIO pins:
  - GPIO 16 (LED 1)
  - GPIO 12 (LED 2)

## Software Dependencies
- Linux with libgpiod support
- pthread library
- I2C development libraries
- GCC compiler

## System Architecture

### Tasks Overview
| Task | Priority | Period | Function |
|------|----------|--------|----------|
| Task_Blink_Led16 | 50 | 10ms | Fast LED blink pattern |
| Task_Blink_Led12 | 40 | 250ms | Slow LED blink pattern |
| Task_DS3231 | 60 | 1000ms | Read time from RTC |
| Task_Oled | Default | Event-driven | Update OLED display |

### Thread Synchronization
- **Mutex locks**: Protect shared resources (GPIOs, time data, OLED)
- **Condition variables**: Signal tasks when timers expire
- **eventfd**: Producer-consumer communication between DS3231 and OLED tasks

### Timer Configuration
1. **Timer 1**: 10ms - Triggers LED 16 blinking
2. **Timer 2**: 250ms - Triggers LED 12 blinking
3. **Timer 3**: 1000ms - Triggers DS3231 time reading

## Build Instructions

### Compile the project:
```bash
make -f make.mk
```

### Clean build artifacts:
```bash
make -f make.mk clean
```

### Debug build:
```bash
make -f make.mk DEBUG=1
```

## Running the Application

### Standard execution:
```bash
./Prj2_EventTrigger
```

### With elevated privileges (for real-time scheduling):
```bash
sudo ./Prj2_EventTrigger
```

**Note**: Real-time thread priorities require root privileges or appropriate capabilities.

## Code Structure

```
Prj2_EventTrigger/
├── main.c              # Main application with task implementations
├── main.h              # Header with includes and declarations
├── GPIO_Init.c/h       # GPIO initialization and control
├── DS3231.c/h          # DS3231 RTC driver
├── OLED_SSD1306.c/h    # SSD1306 OLED display driver
└── make.mk             # Makefile for building the project
```

## Functional Description

### LED Blinking
- **LED 16**: Fast blink pattern (50/50 duty cycle at 10Hz)
- **LED 12**: Slow blink pattern (50/50 duty cycle at 2Hz)

### OLED Display
Displays real-time information updated every second:
- Current time (HH:MM:SS)
- Day of week
- Current date (DD/MM/YYYY)

### Real-Time Clock
- Reads DS3231 RTC via I2C every second
- Updates shared time structure with mutex protection
- Triggers OLED display update via eventfd

## Inter-Thread Communication Flow
```
Timer 3 (1s) → DS3231 Task → Read RTC → Update shared_time → Signal eventfd
                                                                      ↓
                                                            OLED Task → Display Update
```

## Thread Priority Rationale
- **DS3231 (Priority 60)**: Highest priority ensures timely RTC reads
- **LED 16 (Priority 50)**: Medium-high for fast blinking precision
- **LED 12 (Priority 40)**: Medium priority for slower blink rate
- **OLED (Default)**: Event-driven, no strict timing requirements

## Troubleshooting

### Permission denied errors:
```bash
sudo ./Prj2_EventTrigger
```

### I2C device not found:
```bash
sudo i2cdetect -y 1
```
Verify DS3231 (0x68) and SSD1306 (0x3C) are detected.

### GPIO errors:
Check that gpiod is properly installed and GPIO pins are available.

## Future Enhancements
- Add button interrupt handling
- Implement data logging
- Add configuration file support
- Network time synchronization
- Multiple display pages

## License
This project is open-source and available for educational purposes.

## Author
Tai Nguyen (DucTai189)

## Repository
https://github.com/DucTai189/TaiNguyen
