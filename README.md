# LED toggled by an external interrupt

Toggles an LED on PE8 each time a rising edge arrives on PA1, for example from a push button. PE8 is configured
by hand with `HAL_GPIO_Init()` instead of in CubeMX.

| | |
|---|---|
| MCU | STM32F429ZI (CubeMX board STM32F429I-DISC1), 180 MHz |
| Input | PA1, external interrupt on the rising edge (EXTI1) |
| Output | PE8, push-pull output configured in `main.c` |
| Tools | STM32CubeIDE, CubeMX 6.14, STM32Cube FW_F4 1.28.2 |

## How it works

- `USER CODE BEGIN 2` enables the GPIOE clock and fills a `GPIO_InitTypeDef` for PE8 (output push-pull, no pull,
  medium speed) before calling `HAL_GPIO_Init(GPIOE, &pLed)`.
- `EXTI1_IRQHandler()` in `stm32f4xx_it.c` toggles PE8. The main loop is empty.
- The commented-out code in `main.c` shows the polling version that was tried first: reading a button on PA0
  and copying its state to the LED.

## Run it

1. In STM32CubeIDE: File › Import › Existing Projects into Workspace, and select this folder.
2. Connect an LED with a resistor from PE8 to GND, and a button or signal to PA1. On the STM32F429I-DISC1, PA1 is
   also wired to the gyroscope's INT1 output.
3. Build and flash. Each rising edge on PA1 toggles the LED.
