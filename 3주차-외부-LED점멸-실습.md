# 목차
* ESP32 핀맵 설명
* ESP32의 ADC 및 DAC
* ESP32의 PWM
* 외부 LED 점멸 코드
* 점멸 영상
* 후기

# ESP32 핀맵

![스크린샷(14)](https://github.com/deveio/2024-smart-device/assets/127230290/abc326c8-a979-44ca-8ef3-79cb756317a5)

ESP32 Devkit은
EN, VIN, 3V3, GND핀 및 입력 전용핀(34, 35, 36, 39) 제외한 모든 핀을 디지털 출력으로 사용할 수 있다.
34,35,36,39는 아날로그 출력으로 사용된다.

* EN (Enable): 이 핀은 ESP32를 활성화 또는 비활성화하는 데 사용되며 일반적으로 이 핀은 풀업 또는 풀다운 저항기와 함께 사용되고 활성화 상태로 유지되도록 구성된다. 

* VIN (Voltage In): 이 핀은 외부 전원 공급을 받는 핀입니다. ESP32에 외부 전원을 공급하려면 이 핀을 사용하여 전압을 입력해야 합니다. 주로 이 핀은 5V의 전원을 입력으로 받지만, ESP32는 3.3V로 동작하기 때문에 외부 전원을 연결할 때는 전압이 ESP32의 동작 전압에 맞는지 확인해야 한다.

* 3V3 (3.3V): 이 핀은 ESP32에서 사용되는 3.3V의 전압을 출력하는 핀입니다. 주로 외부 장치나 센서와의 통신 시에 사용됩니다. 이전 핀과는 달리 이것은 출력 핀으로 사용되므로, ESP32의 3.3V 전원을 다른 장치에 제공하는 데 사용된다.

* GND (Ground): 이 핀은 전기적으로 공통 지점으로, 모든 회로의 기준 전압을 제공하고 전원의 리턴 경로를 제공하여 전류가 흐를 수 있도록 한다. 
GND 핀은 회로의 다른 부분과 공통 전압을 유지하는 데 사용된다.(GND는 -극 사용)

# ADC 및 DAC의 정의

* ESP32의 ADC(Analog to Digital Converter)는 아날로그 입력 신호를 디지털 값으로 변환하는 기능을 제공한다.

* ADC는 주로 센서에서 받은 빛의 강도, 온도, 습도 등과 같은 물리적인 값들을 디지털로 읽어들이는 데 사용되며 이를 통해 ESP32는 주변 환경을 모니터하고 제어하는 IoT 응용 프로그램을 개발할 수 있다.

* ESP32의 DAC(Digital to Analog Converter)는 디지털 신호를 아날로그로 변환하는 기능을 제공한다.

* ESP32의 DAC를 사용하여 디지털로 생성된 음악 또는 음성 데이터를 아날로그로 변환하여 스피커에 출력할 수 있다.

# ESP32의 PWM
ESP32의 PWM(Pulse Width Modulation)은 디지털 출력을 생성하는 기능이며 이는 주기적으로 반복되는 펄스를 생성하여 디지털 신호를 아날로그와 유사한 형태로 표현한다.

# ESP32의 LED 점멸 코드(디지털 출력)

const int ledPin = 4; 

void setup() {
 
pinMode(ledPin, OUTPUT); 
}

void loop() { 
digitalWrite(ledPin, HIGH);  
delay(1000);                      
digitalWrite(ledPin, LOW);   
delay(1000);                      
}

# 점멸 영상

https://github.com/deveio/2024-smart-device/assets/127230290/15484566-afc2-4552-ad79-50682837a4ad

#  ESP32의 LED 점멸 코드(아날로그 출력)

const int ledPin = 4;
 
void setup() {
 
pinMode(ledPin, OUTPUT); 
}

void loop() { 

for (int i = 0; i <= 255; i++) {

analogWrite(ledPin, i);
delay(5);
}

for (int i = 255; i >= 0; i--) {

analogWrite(ledPin, i);
delay(5);
}

}

# 점멸 영상

https://github.com/deveio/2024-smart-device/assets/127230290/3ec3b841-581f-42c2-a7f8-2128cf7c30bd

# 버튼을 활용한 LED 점멸 코드(디지털 입력)

const int buttonPin = 33; // 버튼 핀 번호

const int ledPin = 4;  // LED 핀 번호

int buttonState = 0;   // 버튼 상태를 읽기 위한 번호

void setup(){  // LED핀을 출력으로 초기화

pinMode(ledPin, OUTPUT);  // 푸시버튼 핀을 입력으로 초기화

pinMode(buttonPin, INPUT); 
}

void loop(){

buttonState = digitalRead(buttonPin); 

if (buttonState == LOW){

digitalWrite(ledPin, HIGH); 

} else{

digitalWrite(ledPin,LOW);
 
}

}

# 점멸 영상

https://github.com/deveio/2024-smart-device/assets/127230290/5cfdb278-eece-4fc5-b581-aafc05ff52a3

# 가변 저항을 이용한 LED점멸 코드

const int potPin = 34;

const int ledPin = 4;

int potValue = 0; 

void setup(){

pinMode(potPin, INPUT);

pinMode(ledPin, OUTPUT);
}

void loop() {

potValue = analogRead(potPin); 

analogWrite(ledPin, map(potValue, 0, 4095, 0, 255));

delay(500);

}

# 점멸 영상

https://github.com/deveio/2024-smart-device/assets/127230290/f7e8972d-592f-4ccd-bdd8-3f77907ee560

# 후기
* ESP32를 통해 다양한 실습을 하면서 아두이노를 더 깊이 있게 알 수 있었고 ESP32를 활용하여 많은 제품을 만들 수 있겠다는 생각을 가지게 되었다.
* LED 실습을 통해 프로그래밍 언어와 센서의 작동원리에 대해 알아볼 수 있는 시간이었다.  



