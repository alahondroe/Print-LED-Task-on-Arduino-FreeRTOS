# Print-LED-Task-on-Arduino-FreeRTOS

The button task uses digitalRead() to detect when the button input goes LOW, which indicates a press because the pin is configured with INPUT_PULLUP. When a press is detected, the task toggles the LED state and includes a short debounce delay to prevent false triggers caused by mechanical button noise. It also waits until the button is released before accepting another press.

Demonstration: https://youtube.com/shorts/F7nJpIKRbrk?feature=share 
