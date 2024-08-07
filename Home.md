# Welcome to the graphene wiki!

## Overview
Graphene is a lightweight, versatile graphics library designed for embedded devices such as STM32, ESP32, and Arduino boards. It provides a comprehensive suite of graphical functions, making it easy to create sophisticated user interfaces and visualizations. The library is RTOS-independent and hardware-independent, ensuring seamless integration across various platforms.

## Features
- Hardware Independence: Compatible with various embedded platforms (e.g., STM32, ESP32).
- RTOS Independence: Works with FreeRTOS, Zephyr, and other RTOS.
- Graphical Elements: Supports buttons, sliders, labels, and more.
- Drawing Primitives: Includes lines, rectangles, circles, and text.
- Customizable Drivers: Easily implement touch and display drivers for different hardware.

## Getting Started
To begin using Graphene in your project:

- Installation: Add the library to your project. You may do it either by cloning the repository of installing from [PlatformIO Registry](https://registry.platformio.org/libraries/javiercont97/Graphene)
- Configuration: Modify build flags in platformio.ini or CMakeLists.txt.
- Examples: Explore the provided examples to understand usage and features.

Refer to the [Getting started page](https://github.com/javiercont97/graphene/wiki/Getting-started) for more in-depth details.

## Build Instructions
### PlatformIO
Add the following build flags to your platformio.ini:

```ini
build_flags =  
    -std=gnu++2a
    -std=c++2a
build_unflags = 
    -fno-rtti
    -std=gnu++14
```

### CMake
Add these macro definitions in your CMakeLists.txt:

```cmake
# Enable the image format feature import/export
add_definitions(-DENABLE_GRAPHENE_IMAGE_FORMAT)

# Board+Display specific drivers (display and touch). Use only one at a time
add_definitions(-DENABLE_STM32F769I_DRIVERS)
add_definitions(-DENABLE_NODEMCU_DRIVERS)
```

## Documentation
- API Reference: Detailed API documentation for all functions.
- Examples: Step-by-step examples to help you get started.

## License
Graphene is licensed under the MIT License. See the [LICENSE file](https://github.com/javiercont97/graphene/blob/main/LICENSE) for more details.