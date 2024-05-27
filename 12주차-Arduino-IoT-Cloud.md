# 목차

* Arduino IoT Cloud
* NTP의 정의 및 특징
#  실습
* 아두이노 클라우드 설정 및 LED와 온도 모듈 제어
* OLED 디스플레이(Hello world 출력)
* OLED 디스플레이(현재 시간 출력)

# Arduino IoT Cloud
* Arduino IoT Cloud는 Arduino 플랫폼에서 제공하는 IoT(Internet of Things) 서비스를 통합적으로 관리하고 제어할 수 있는 클라우드 기반의 솔루션이다 이 서비스를 통해 사용자는 IoT 기기를 쉽고 효율적으로 연결하고 제어할 수 있다. 

# NTP의 정의 및 특징
* NTP(Network Time Protocol)는 컴퓨터 시스템 간의 시간 동기화를 위한 프로토콜이고 NTP는 네트워크를 통해 시간 서버로부터 정확한 시간을 받아와서 클라이언트 컴퓨터의 시간을 동기화하는 데 사용된다 이를 통해 네트워크 상의 모든 장치가 동일한 시각을 유지할 수 있으며 정확하고 신뢰할 수 있는 시간 동기화를 제공하기 때문에 다양한 네트워크 환경에서 널리 사용된다.

# 주요특징

* 시간 동기화: NTP는 인터넷이나 로컬 네트워크에 연결된 여러 장치 간의 시간을 정확하게 맞춰준다.
* 시간 서버는 고정밀 시계, GPS, 원자 시계 등과 연결되어 있어 정확한 시간을 제공한다.

* 계층 구조: NTP는 계층 구조를 사용하여 시간 서버를 구성한다 이 계층 구조는 스트래텀(Stratum) 레벨로 불리며, 최상위 시간 서버(스트래텀 0)는 가장 정확한 시간 소스를 가지고 있고, 하위 레벨로 내려갈수록 시간 정확도가 떨어진다.

* 알고리즘: NTP는 클라이언트와 서버 간의 통신을 통해 시간 오차를 계산하고 이를 보정하는 알고리즘을 사용한다.
* 네트워크 지연, 패킷 전송 시간 등을 고려하여 정확한 시간을 계산한다.

* 보안: NTP는 인증 메커니즘을 사용하여 시간 정보의 신뢰성을 확보할 수 있다.
* 보안 기능을 통해 악의적인 공격으로부터 시간을 보호한다.

# 실습 (아두이노 클라우드 설정 및 LED와 온도 모듈 제어)

* 회로구성

![스크린샷(112)](https://github.com/deveio/2024-smart-device/assets/127230290/ab410c4d-41bd-4f09-8ac3-9ee655af4ff5)

* 먼저 아두이노 클라우드에 접속 한 후 로그인한다.

![스크린샷(86)](https://github.com/deveio/2024-smart-device/assets/127230290/2207cb11-efe1-4060-b90a-8466eea9bce5)

*  Things에 들어가서 Create thing을 누른다

![스크린샷(87)](https://github.com/deveio/2024-smart-device/assets/127230290/f78c62d2-1375-488b-b151-713495e568f0)

![스크린샷(88)](https://github.com/deveio/2024-smart-device/assets/127230290/7afab83a-4f3a-47e2-a4c2-0d59ab2e2de3)

* 이름을 설정하고 ADD를 누른다.

![스크린샷(89)](https://github.com/deveio/2024-smart-device/assets/127230290/5dd7b728-9be9-47d5-ba07-ff39a0bd734d)

* LED 상태를 제어하기 위해 led_state 변수를 추가한다.

![스크린샷(90)](https://github.com/deveio/2024-smart-device/assets/127230290/74e814be-9b53-48c2-be67-40f1408d96a9)

* 온습도 센서를 모니터링 하기 위한 temperature 변수를 추가한다.

![스크린샷(91)](https://github.com/deveio/2024-smart-device/assets/127230290/58c6354e-61f7-49c5-b4d9-e658029bc37b)

* Associated Device에서 Select Device를 선택한다.

![스크린샷(92)](https://github.com/deveio/2024-smart-device/assets/127230290/d358eb87-31a6-4d09-8a48-be339688f980)

* SET UP NEW DEVICE를 누른 뒤 Third party device를 누른다.

![스크린샷(93)](https://github.com/deveio/2024-smart-device/assets/127230290/1e239c6e-8d4b-4b32-a480-714d8851a1bc)

![스크린샷(94)](https://github.com/deveio/2024-smart-device/assets/127230290/6952a02e-ba75-4505-a699-008ec4e24290)

* ESP32를 선택하고 드롭다운 메뉴에서 DO IT ESP32 DEVKIT V1을 선택하고 DEVICE의 이름을 정하고 다음으로 진행한다.

![스크린샷(95)](https://github.com/deveio/2024-smart-device/assets/127230290/fd18d2bf-9ea2-4c80-87cf-54a7cb214d61)

![스크린샷(96)](https://github.com/deveio/2024-smart-device/assets/127230290/6af10511-d5c4-4118-895a-98f70ffeeaea)

* device id와 security key를 받게되고 security key는 이 화면에서만 조회가 가능하므로 메모해둔다.

![스크린샷(97)](https://github.com/deveio/2024-smart-device/assets/127230290/50726bc5-4e48-4f87-89b4-c9b0695109c3)

* NetWork 섹션에서 Configure를 선택한다.

![스크린샷(98)](https://github.com/deveio/2024-smart-device/assets/127230290/8f927928-a375-4635-9b0c-40895e0e00d1)

* 와이파이 이름 및 비밀번호와 security key를 입력한 후 저장한다.

![스크린샷(99)](https://github.com/deveio/2024-smart-device/assets/127230290/8dc80ed1-2bc4-4570-b248-2d5c67c8667e)

* sketch 탭에서는 자동으로 생성된 스케치 파일을 볼 수 있다.'

![스크린샷(100)](https://github.com/deveio/2024-smart-device/assets/127230290/e8a2438d-7743-48af-83d9-e0cc51b77187)

* 프로그램을 보드에 업로드하려면 업로드 버튼을 클릭만 하면 된다.
* USB 포트를 통해 스케치를 업로드하려면 Create Agent가 필요하다.
* 스케치 탭에 들어왔을 때 아래 메시지 창이 뜬다면  Create Agent가 설치되어 있지 않은 것이다.
* Learn More를 누르면 다운로드 링크를 확인 할 수 있다.

![스크린샷(101)](https://github.com/deveio/2024-smart-device/assets/127230290/8ecc344a-46a0-481c-afe9-31cf7a322493)

* 대시보드는 클라우드를 통해 보드와 상호작용하기 위한 시각적 사용자 인터페이스이다.
* IoT 프로젝트에 요구 사항에 따라 다양한 설정이 가능하다.
* 아두이노 클라우드 홈페이지에서 대시보드 메뉴를 클릭하여 대시보드에 액세스할 수 있다.

![스크린샷(102)](https://github.com/deveio/2024-smart-device/assets/127230290/9556fd2a-9344-4ce2-9814-271e9f005838)

* 위젯이라는 것을 만들 수 있으며 위젯은 우리가 만드는 변수의 시각적 표현이다.

![스크린샷(103)](https://github.com/deveio/2024-smart-device/assets/127230290/628f3a2b-e36f-422a-8c83-b09453d9363d)

* led_state 변수를 제어할 스위치 위젯을 선택한다 위젯의 이름을 정해둔 뒤 Link Variable 버튼을 누른다.
* 디바이스(ESP32)와 변수(led_state)를 선택하여 위젯에 연결해준다.

![스크린샷(104)](https://github.com/deveio/2024-smart-device/assets/127230290/3df1f6df-17d0-4aa7-b6d7-47e31723002b)

![스크린샷(106)](https://github.com/deveio/2024-smart-device/assets/127230290/9d1ce4c9-806e-4f66-9c4c-b4cc09edf7e6)

* temperature를 모니터링할 차트 위젯을 추가한다.
* 디바이스와 변수를 선택하여 연결해준다.

![스크린샷(107)](https://github.com/deveio/2024-smart-device/assets/127230290/406c211d-f03b-42e5-aba7-95f6072b1035)

![스크린샷(108)](https://github.com/deveio/2024-smart-device/assets/127230290/93668bfe-314f-4aad-9719-e50cf6f431d1)

* 위젯 크기를 수정하거나 스마트폰 어플의 화면도 편집이 가능하다.

![스크린샷(109)](https://github.com/deveio/2024-smart-device/assets/127230290/6fa04f49-a387-4794-bba1-95adbad62891)

# 실습 결과

https://github.com/deveio/2024-smart-device/assets/127230290/8e9d5721-052f-4a88-9dee-8a2030ad0582

# 실습 OLED 디스플레이 (Hello world 출력)

* 회로구성

![스크린샷(111)](https://github.com/deveio/2024-smart-device/assets/127230290/5e5ef4cf-f76b-4d01-99da-85c8351e4a43)

* Adafruit_SSD1306 라이브러리와 Adafruit_GFX 라이브러리를 설치한다.

![스크린샷(110)](https://github.com/deveio/2024-smart-device/assets/127230290/03fc2f89-7dcc-4e2d-bfc2-11f7ba965181)

# 코드

```cpp
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 32

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

void setup() {
  Serial.begin(9600);

  // OLED 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("SSD1306 오류");
    while (true);
  }

  // OLED 디스플레이 클리어
  display.clearDisplay();
}

void loop() {
  // "Hello, World!"를 크기가 다른 세 개의 텍스트로 표시
  display.clearDisplay();
  
  // 크기 6의 폰트로 텍스트 표시
  display.setTextSize(1);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);
  display.println("Hello, World!");

  // 크기 8의 폰트로 텍스트 표시
  display.setTextSize(2);
  display.setTextColor(WHITE);
  display.setCursor(0, 15);
  display.println("Hello, World");

  display.display();
  delay(2000);
}

```
# 결과

![KakaoTalk_20240528_042740683](https://github.com/deveio/2024-smart-device/assets/127230290/505ea6b1-8118-4e21-a8ae-ed1871613cf7)

# OLED 디스플레이(현재 시간 출력)

* 코드

```cpp
#include <WiFi.h>  // WiFi 통신을 위한 라이브러리
#include <time.h>  // 시간과 관련된 함수를 위한 라이브러리

#include <Adafruit_GFX.h>      // 디스플레이를 위한 그래픽 라이브러리
#include <Adafruit_SSD1306.h>  // SSD1306 OLED 디스플레이를 위한 라이브러리
// SSD1306 디스플레이 객체 초기화
Adafruit_SSD1306 display = Adafruit_SSD1306(128, 32, &Wire, -1);

const char* ssid = "home iptime";          // 여기에 사용하는 WiFi 네트워크 이름 (SSID)을 입력하세요
const char* password = "asd@145236";  // 여기에 사용하는 WiFi 네트워크 비밀번호를 입력하세요

int GMTOffset = 60 * 60 * 9;  // 시간 오프셋 설정, 한국은 UTC/GMT +9입니다.
int daylightOffset = 0;       // 국가에서 서머타임을 사용하는 경우 오프셋 값을 설정하세요.

const String weekDays[7] = { "Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat" };  // 요일 이름 배열

void setup() {
  Serial.begin(115200);  // 디버깅을 위한 시리얼 통신 시작

  // SSD1306 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println(F("SSD1306 초기화 실패"));
    while (1)
      ;  // 디스플레이 초기화에 실패하면 프로그램 실행 중지
  }

  delay(2000);                  // 2초 동안 대기
  display.clearDisplay();       // 디스플레이 지우기
  display.setTextSize(1);       // 텍스트 크기를 1로 설정
  display.setCursor(0, 0);      // 커서 위치를 디스플레이 왼쪽 위 모서리로 설정
  display.setTextColor(WHITE);  // 텍스트 색상을 흰색으로 설정

  WiFi.begin(ssid, password);  // 제공된 SSID와 비밀번호를 사용하여 WiFi 네트워크에 연결
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting...");
  }

  Serial.println("Connected to Wi-Fi!");
  // 시간 설정을 위한 NTP 서버 설정
  configTime(GMTOffset, daylightOffset, "pool.ntp.org", "time.nist.gov");
}


void loop() {

  // 현재 시간 가져오기
  time_t rawtime = time(nullptr);
  struct tm* timeinfo = localtime(&rawtime);

  // 시리얼 모니터에 날짜 출력
  Serial.print(timeinfo->tm_mday);
  Serial.print("/");
  Serial.print(timeinfo->tm_mon + 1);
  Serial.print("/");
  Serial.print(timeinfo->tm_year + 1900);

  Serial.print(" ");

  // 시리얼 모니터에 시간 출력
  Serial.print("Time: ");
  Serial.print(timeinfo->tm_hour);
  Serial.print(":");
  Serial.print(timeinfo->tm_min);
  Serial.print(":");
  Serial.println(timeinfo->tm_sec);

  // OLED 디스플레이 초기화
  display.clearDisplay();
  display.setTextSize(3);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);

  // 시간 출력
  if (timeinfo->tm_hour < 10)
    display.print("0");
  display.print(timeinfo->tm_hour);

  display.print(":");

  if (timeinfo->tm_min < 10)
    display.print("0");
  display.print(timeinfo->tm_min);

  display.print(":");

  // 초 출력
  display.setTextSize(2);
  display.setCursor(102, 5);

  if (timeinfo->tm_sec < 10)
    display.print("0");
  display.print(timeinfo->tm_sec);

  // 날짜 출력
  display.setTextSize(1);
  display.setCursor(0, 25);
  display.print(timeinfo->tm_mday);
  display.print("/");
  display.print(timeinfo->tm_mon + 1);
  display.print("/");
  display.print(timeinfo->tm_year + 1900);

  display.print(" ");
  display.print(weekDays[timeinfo->tm_wday]);

  // 디스플레이에 표시
  display.display();

  delay(1000);
}
```
# 결과

![KakaoTalk_20240528_044639633](https://github.com/deveio/2024-smart-device/assets/127230290/44d0d128-4ea7-42f1-a267-f0c99c10233a)


# 후기

* 이 실습을 통해서 NTP와 아두이노 IoT Cloud에 대해서 알아볼 수 있는 시간이 되었고 NTP 정보를 활용해서 OLED를 통해 실시간으로 시간을 출력할 수 있다는 점이 신기하게 느껴져 흥미로웠다.































