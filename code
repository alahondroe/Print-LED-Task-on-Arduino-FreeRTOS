#include <Arduino_FreeRTOS.h>
#include <stdbool.h>

const uint8_t BUTTON_PIN = 2;
const uint8_t LED_PIN = 13;

void Task_Print(void *param);
void Task_Button(void *param);

TaskHandle_t TaskHandle_Print;
TaskHandle_t TaskHandle_Button;

void setup(){
  Serial.begin(115200);

  pinMode(BUTTON_PIN, INPUT_PULLUP);
  pinMode(LED_PIN, OUTPUT);

  while(!Serial){
  }

  BaseType_t result;

  result = xTaskCreate(Task_Print,"PrintTask",256,NULL,1,&TaskHandle_Print);

  if(result != pdPASS){
    Serial.println("Failed to create PrintTask");
  }

  result = xTaskCreate(Task_Button,"ButtonTask",256,NULL,1,&TaskHandle_Button);

  if(result != pdPASS){
    Serial.println("Failed to create PrintButton");
  }

  vTaskStartScheduler();

  Serial.println("Failed to start scheduler");

  for(;;){
  }
}

void loop(){
}

void Task_Print(void *param){
  (void)param;

  for(;;){
    Serial.println("Print Task is running");

    vTaskDelay(pdMS_TO_TICKS(1000));
  }
}

void Task_Button(void *param){
  (void)param;

  bool ledState = false;
  for(;;){
    bool ButtonPressed = (digitalRead(BUTTON_PIN) == LOW);
    if(ButtonPressed){
      ledState = !ledState;
      digitalWrite(LED_PIN,ledState);

      //debounce
      vTaskDelay(pdMS_TO_TICKS(50));

      //waits for user to release button
      while(digitalRead(BUTTON_PIN) == LOW){
      vTaskDelay(pdMS_TO_TICKS(10));
    }
  }

    //frees up the CPU
    vTaskDelay(pdMS_TO_TICKS(10));
  }
}
