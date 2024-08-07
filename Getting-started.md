# Introduction
This guide will walk you through the steps to set up and use the Graphene library in your PlatformIO project. PlatformIO is an open-source ecosystem for IoT development with a cross-platform build system and library manager.

## Prerequisites
Before you begin, ensure you have the following installed:
- [Visual Studio Code](https://code.visualstudio.com)
- [PlatformIO IDE](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide)

## Installation
### Project setup
- Open Visual Studio Code.
- Open the PlatformIO Home by clicking on the PlatformIO icon in the sidebar.
- Click on “New Project” and configure your project:  
Name: Choose a name for your project.  
Board: Select your development board (e.g., STM32, ESP32).  
Framework: Choose the appropriate framework (e.g., Arduino, ESP-IDF).
- Click “Finish” to create your project.

### Adding Graphene library
- **Option (A)** (Recommended): Install the library using PlatformIO registry  
![image](https://github.com/user-attachments/assets/21be61fd-a739-4568-8b21-0e80fed2ead9)
- **Option (B)**: Install the library by cloning the library into the lib folder.  
Open a terminal in your project directory and run the following commands
```bash
cd lib
git clone git@github.com:javiercont97/graphene.git
```

You should have the following file structure. Make sure you have a folder named graphene in your project's **lib** directory  
![image](https://github.com/user-attachments/assets/a790ea57-d78f-4eca-bdac-81746fc85f10)

### Configuring the library
By default Graphene comes with board/display specific drivers disabled, so you will need to enable required drivers and c++2a in your `platformio.ini` file. To enable the necessary features, add the following build flags:
```ini
build_flags =  
    -std=gnu++2a
    -std=c++2a
    -D ENABLE_STM32F769I_DRIVERS
build_unflags = 
    -fno-rtti
    -std=gnu++14
```

In this example I am using the [STM32f769I Discovery board](https://www.st.com/en/evaluation-tools/32f769idiscovery.html) with mbedos, by adding the `-D ENABLE_STM32F769I_DRIVERS` flag I am enabling the library's build-in drivers drivers for the touch screen on this board. If either your board or your display is not explicitly supported by the library you can always create your own drivers by implementing the correct interfaces, more details in the [Creating custom drivers page](https://github.com/javiercont97/graphene/wiki/Creating-custom-drivers)

### Next steps
Now you can start developing graphical user interfaces with graphene. You can either continue reading:
- [Examples](https://github.com/javiercont97/graphene/wiki/Examples) page for common use cases of the library
- [API reference](https://github.com/javiercont97/graphene/wiki/API-reference) for more in-depth information about the library components, drivers and utility classes