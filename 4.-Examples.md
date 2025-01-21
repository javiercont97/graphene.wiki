# Introduction
This page provides a collection of examples demonstrating the capabilities of the Graphene library. These examples cover basic drawing primitives, the layout system, managing multiple views/pages, and creating custom widgets. Each example is designed to help you understand and utilize the features of Graphene in your projects.

## Before you begin
All of the following examples were created using [STM32f769I Discovery](https://www.st.com/en/evaluation-tools/32f769idiscovery.html) board but should work with minor changes on any other platform. Find the source code at [Graphene demo](https://github.com/javiercont97/graphene-demo) repository.

## Examples
### Drawing primitives
Graphene has many drawing functions that allow users to compose splash screens and custom widgets.

```cpp
void shapes(GrapheneDrivers::STM32F769I_Canvas &screenDriver,
			rtos::Kernel::Clock::duration_u32 timeout = 5000ms) {
	screenDriver.clear(Graphene::NAVY);

	screenDriver.drawRectangle({10, 10}, 100, 100, Graphene::WHITE);
	screenDriver.drawCircle({200, 200}, 50, Graphene::RED);
	screenDriver.drawLine({0, 0},
						  {screenDriver.getWidth(), screenDriver.getHeight()},
						  Graphene::GREEN);
	screenDriver.drawPolygon({{150, 100}, {200, 130}, {120, 150}},
							 Graphene::PINK);

	screenDriver.fillRectangle({400, 80}, 100, 100, Graphene::LIME_GREEN);
	screenDriver.fillCircle({500, 300}, 50, Graphene::AQUA);
	screenDriver.fillPolygon({{450, 200}, {500, 230}, {420, 250}},
							 Graphene::YELLOW);

	ThisThread::sleep_for(timeout);
}
```
This is the result of the function `shapes` in a canvas that has 800x480 resolution.
![shapes_example](https://github.com/user-attachments/assets/3ab8d03d-fd1d-4aeb-af54-9b0172fca17c)

### Color picker
Color pickers are tools that let users select a color interactively. In the following examples a Graphene application with a paginated view will be needed to contain all these examples.

```cpp

```

### Simple calculator

### Creating a custom widget

### Using Custom fonts