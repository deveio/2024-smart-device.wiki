# 목차

* Firebased의 정의

* Firebase를 사용하는 이유

* Firebase 프로젝트 만들기

* Realtime Database 설정

* Firebase 인증 등록

* 실습 및 코드

* 실습 결과

# Firebase의 정의

* Firebase 는 BaaS(Backend-as-a-Service) 플랫폼으로 제공되는 포괄적인 도구 및 서비스 제품군으로 개발자가 모바일 및 웹 애플리케이션을 모두 쉽게 생성, 실행 및 확장할 수 있도록한며 실시간 데이터베이스, 인증, 스토리지, 호스팅 및 기타 기능을 제공하며 모두 단일 플랫폼에서 관리된다.

* 핵심적으로 Firebase 는 연결된 모든 기기에서 실시간으로 데이터를 동기화하는 실시간 데이터베이스를 제공한 데이터베이스는 개발자가 유연하고 확장 가능한 방식으로 데이터를 저장할 수 있는 NoSQL 문서 지향 데이터 모델이 사용된다 데이터는 JSON 형식으로 저장되며 데이터베이스는 원자 트랜잭션 및 실시간 이벤트 알림을 지원한다.

* Firebase 는 강력한 인증 서비스를 제공하므로 개발자가 앱에서 보안 사용자 인증을 쉽게 구현할 수 있으며 이메일/암호, 전화번호와 같은 여러 인증 공급자와 Google, Facebook 및 Twitter와 같은 인기 있는 타사 공급자를 지원한다.

* 또한 Firebase 는 정적 호스팅 솔루션을 제공하므로 개발자가 HTML, CSS 및 JavaScript 파일과 같은 Firebase 플랫폼에서 직접 웹 자산을 호스팅할 수 있다 이를 통해 복잡한 서버 측 설정 및 구성 없이도 웹 앱을 쉽게 배포하고 확장할 수 있다.

# Firebase를 사용하는 이유

* 실시간 데이터베이스: Firebase는 실시간 데이터베이스를 제공하여 데이터를 실시간으로 동기화할 수 있다 이는 실시간 채팅 애플리케이션 또는 협업 앱과 같이 실시간으로 업데이트가 필요한 애플리케이션에 적합하다.

* 서버리스 백엔드: Firebase의 백엔드 서비스는 서버 관리 없이 애플리케이션 로직을 실행할 수 있으며 Firebase Functions를 사용하여 서버리스 백엔드 로직을 구축할 수 있다.

* 인증 및 사용자 관리: Firebase Authentication을 사용하면 이메일/비밀번호, 소셜 로그인 (구글, 페이스북 등), 전화번호 인증 등을 통해 간편하게 사용자를 인증하고 관리할 수 있다.

* 스토리지: Firebase Storage를 사용하여 사용자가 업로드한 파일(이미지, 비디오 등)을 안전하게 저장하고 관리할 수 있다.

* 분석 및 테스트: Firebase는 앱의 사용자 동작을 분석하고 성능을 모니터링할 수 있는 기능을 제공합니다. 또한, 앱의 버그를 식별하고 개선할 수 있는 테스트 래버를 제공한다.

* 호스팅: Firebase Hosting을 사용하여 정적 웹 페이지를 빠르고 안전하게 호스팅할 수 있다.

* 실시간 알림: Firebase Cloud Messaging을 사용하여 사용자에게 푸시 알림을 전송할 수 있다.

* 머신러닝: Firebase ML Kit을 사용하여 모바일 애플리케이션에 머신러닝 모델을 쉽게 통합할 수 있다.

#  Firebase 프로젝트 만들기

* (1). Firebase 콘솔 https://console.firebase.google.com/ 에 구글 아이디로 로그인 및 프로젝트 만드기를 선택한다

![스크린샷(59)](https://github.com/deveio/2024-smart-device/assets/127230290/55b1f1ae-6422-4ef8-951b-011483b942f6)

* (2). 프로젝트 이름을 입력한 후 안내에 따라 계속 진행한다.

![스크린샷(60)](https://github.com/deveio/2024-smart-device/assets/127230290/632256e6-8295-48c5-9084-732eb24cc8b4)

![스크린샷(61)](https://github.com/deveio/2024-smart-device/assets/127230290/dd330095-4a85-407d-b5d4-7f620d05fc7f)

# Realtime Database 설정

* (1). "빌드 >Realtime Database" 섹션으로 이동 후, "데이터베이스 만들기"를 클릭합니다.

![스크린샷(62)](https://github.com/deveio/2024-smart-device/assets/127230290/eac5ee6d-a198-47db-b73d-5885dff9a9a1)

![스크린샷(63)](https://github.com/deveio/2024-smart-device/assets/127230290/164f2ecc-f5a7-4834-bfbb-f3ceb72be9cc)


* (2). 데이터베이스 서버의 위치를 설정하고 테스트 모드로 사용 설정한다.

![스크린샷(64)](https://github.com/deveio/2024-smart-device/assets/127230290/4c40fe95-3052-410b-9d47-d8eb7e99110d)

![스크린샷(65)](https://github.com/deveio/2024-smart-device/assets/127230290/4686fce3-e934-406b-8594-6d5683496664)

* (3). 데이터베이스의 URL을 확인 및 복사해 두고 Database의 읽기, 쓰기 규칙을 설정한다.

![스크린샷(67)](https://github.com/deveio/2024-smart-device/assets/127230290/1e4175f3-fba4-4b41-9726-ad019ee90719)

![스크린샷(68)](https://github.com/deveio/2024-smart-device/assets/127230290/4f76b077-4e2d-4d9e-9e20-ec34b9bf86e9)

# Firebase 인증 등록

* (1). Firebase 콘솔의 “빌드 → Authentication” 섹션으로 이동하여 시작하기를 클릭한다.

![스크린샷(69)](https://github.com/deveio/2024-smart-device/assets/127230290/0b13d380-7bb3-476b-ac93-fd6839091afe)

![스크린샷(70)](https://github.com/deveio/2024-smart-device/assets/127230290/fd3ab968-7d51-4f93-a80b-21a6e0281f9e)

* (2). 익명(Anonymous) 방식을 선택하고 사용 설정 On으로 설정한다.

![스크린샷(71)](https://github.com/deveio/2024-smart-device/assets/127230290/04cb3408-a2bf-425c-9e6c-9272828f76ff)

![스크린샷(72)](https://github.com/deveio/2024-smart-device/assets/127230290/949d18a2-f427-4340-a079-2dbf247c43c4)

* (3). 프로젝트 설정으로 이동 및 탭에서 웹 API키를 확인하고 복사해둔다.

![스크린샷(73)](https://github.com/deveio/2024-smart-device/assets/127230290/feac9a4c-6ac3-40fb-b619-1cf85f82b36e)

![스크린샷(74)](https://github.com/deveio/2024-smart-device/assets/127230290/9816ffe7-e1b1-44ca-a48c-b9e3cd1b7121)

# 실습

* (1). 라이브러리 매니저에 들어가 Firebase ESP32 Client by Mobizt를 검색하여 설치한다.

![스크린샷(75)](https://github.com/deveio/2024-smart-device/assets/127230290/ac5f3fec-ef72-442b-bf8c-4f90deda605a)

# 코드


```cpp
#include <WiFi.h>
#include <FirebaseESP32.h>

//Provide the token generation process info.
#include "addons/TokenHelper.h"
//Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "https://esp32-led-124ff-default-rtdb.firebaseio.com/"
#define FIREBASE_AUTH "AIzaSyD6umNvGJrA1cKP-uvSih4FvKl5YvvPhFo"
#define WIFI_SSID "AndroidHotspot1557"
#define WIFI_PASSWORD "asd@145236"

// 내장 LED 핀 설정
#define LED_PIN 2

// Firebase 객체 생성
FirebaseData firebaseData;

FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;
unsigned long sendDataPrevMillis = 0;

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void setup() {
  // 시리얼 통신 초기화
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();

  // API 키를 할당합니다.(필수)
  config.api_key = FIREBASE_AUTH;

  //RTDB URL을 할당합니다.(필수)
  config.database_url = FIREBASE_HOST;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 긴 실행 시간이 필요한 토큰 생성 작업을 위한 콜백 함수를 할당합니다.
  config.token_status_callback = tokenStatusCallback; 

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
  // 내장 LED 핀 설정
  pinMode(LED_PIN, OUTPUT);

  // "/ledState" 경로를 0으로 초기화
  if (Firebase.ready() && signupOK)
  {
    if (Firebase.RTDB.setInt(&firebaseData, "/ledState", 0)){
      Serial.println("PASSED");
      Serial.println("PATH: " + firebaseData.dataPath());
      Serial.println("TYPE: " + firebaseData.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + firebaseData.errorReason());
    }
  }
}
void loop() {
  // Firebase.ready() 함수는 인증 작업을 처리하기 위해 반복적으로 호출되어야 합니다.
  if (Firebase.ready() && signupOK && \
  (millis() - sendDataPrevMillis > 2000 || sendDataPrevMillis == 0))
  {
    sendDataPrevMillis = millis();

    // Firebase에서 LED 상태 가져오기
    int ledState = 0;
    if (Firebase.RTDB.getInt(&firebaseData, "/ledState")) {
      if (firebaseData.dataType() == "int") {
        ledState = firebaseData.intData();
        Serial.println(ledState);
        if (ledState == 1) {
          digitalWrite(LED_PIN, HIGH);
        } else {
          digitalWrite(LED_PIN, LOW);
        }
      }
    }
    else {
        Serial.println(firebaseData.errorReason());
    }
  }
}


```
* define FIREBASE_HOST에는 복사해둔 데이터베이스 URL을 입력한다.

* define FIREBASE_AUTH에는 복사해둔 웹 API키를 입력해준다.


# 빛 감지 센서 값 읽기

* 회로연결

![스크린샷(76)](https://github.com/deveio/2024-smart-device/assets/127230290/bdc3775c-b57b-4750-bc3e-51cffccdfa58)

# 코드


```cpp
int sensorPin = 34;
int value = 0;

void setup() {
  Serial.begin(115200);
}

void loop() {
  value = analogRead(sensorPin);

  Serial.println(value);

  delay(500);
}
```
# 실행결과

![스크린샷(77)](https://github.com/deveio/2024-smart-device/assets/127230290/3802f791-5c00-46d9-b5fd-b18f9d5740ac)

# 빛 센서값 데이터 로깅

* ESP32의 타임스탬프를 사용하여 Firebase 실시간 데이터베이스에 데이터 로깅

# 코드


```cpp
#include <WiFi.h>
#include <FirebaseESP32.h>

// Provide the token generation process info.
#include "addons/TokenHelper.h"
// Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "https://esp32-led-124ff-default-rtdb.firebaseio.com/"
#define FIREBASE_AUTH "AIzaSyB_otVJETnFx0TU80oWxUtdkR6OQyZEAys"
#define WIFI_SSID "AndroidHotspot1557"
#define WIFI_PASSWORD "asd@145236"

// 내장 LED 핀 설정
#define LED_PIN 2

// Firebase 객체 생성
FirebaseData firebaseData;

FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;
unsigned long sendDataPrevMillis = 0;

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void setup() {
  // 시리얼 통신 초기화
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();

  // API 키를 할당합니다.(필수)
  config.api_key = FIREBASE_AUTH;

  // RTDB URL을 할당합니다.(필수)
  config.database_url = FIREBASE_HOST;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("Sign up error: %s\n", config.signer.signupError.message.c_str());
  }

  // 긴 실행 시간이 필요한 토큰 생성 작업을 위한 콜백 함수를 할당합니다.
  config.token_status_callback = tokenStatusCallback; 

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);

  // 내장 LED 핀 설정
  pinMode(LED_PIN, OUTPUT);

  // "/ledState" 경로를 0으로 초기화
  if (Firebase.ready() && signupOK)
  {
    if (Firebase.RTDB.setInt(&firebaseData, "/ledState", 0)){
      Serial.println("PASSED");
      Serial.println("PATH: " + firebaseData.dataPath());
      Serial.println("TYPE: " + firebaseData.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + firebaseData.errorReason());
    }
  }
}

void loop() {
  // Firebase.ready() 함수는 인증 작업을 처리하기 위해 반복적으로 호출되어야 합니다.
  if (Firebase.ready() && signupOK && \
  (millis() - sendDataPrevMillis > 2000 || sendDataPrevMillis == 0))
  {
    sendDataPrevMillis = millis();

    // Firebase에서 LED 상태 가져오기
    int ledState = 0;
    if (Firebase.RTDB.getInt(&firebaseData, "/ledState")) {
      if (firebaseData.dataType() == "int") {
        ledState = firebaseData.intData();
        Serial.println(ledState);
        if (ledState == 1) {
          digitalWrite(LED_PIN, HIGH);
        } else {
          digitalWrite(LED_PIN, LOW);
        }
      }
    }
    else {
      Serial.println(firebaseData.errorReason());
    }
  }
}

```

# Firebase의 데이터 활용

*  EPS32에 시간대별로 저장된 빛 센서의 변화량을 실시간으로 표시해 주는 앱

* (1) 프로젝트를 선택하여 웹 아이콘을 클릭한다.

![스크린샷(78)](https://github.com/deveio/2024-smart-device/assets/127230290/f1228597-5608-4c66-80f8-cf3682209018)

* (2) 앱 이름을 설정하여 등록한다.

* <script> 태그 사용 선택, 스크립트 복사해두기 (html 파일에 사용)

![스크린샷(79)](https://github.com/deveio/2024-smart-device/assets/127230290/623cdee1-c461-4037-8542-a43811a45fe8)

![스크린샷(80)](https://github.com/deveio/2024-smart-device/assets/127230290/5839bdc1-c9c2-4dec-91ea-a22ee6cb85bf)

# 코드


```cpp
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate" />
<meta http-equiv="Pragma" content="no-cache" />
<meta http-equiv="Expires" content="0" />
<title>ESP 데이터 기록 Firebase 앱</title>
<style>
    #chart_div {
        width: 1200px;
        height: 500px;
    }

    #gauge_div {
        height: 300px;
    }

    div {
        display: table;
        margin-right: auto;
        margin-left: auto;
    }
</style>
<!-- Firebase SDK 포함 -->
<script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>

<!-- 필요한 Firebase 기능만 포함 -->
<script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-auth.js"></script>
<script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>

<script>
// 웹 앱의 Firebase 구성 (자신의 Firebase 정보로 수정)
const firebaseConfig = {
      apiKey: " ",
      authDomain: "esp32-led-d38bd.firebaseapp.com",
      databaseURL: "https://esp32-led-d38bd-default-rtdb.firebaseio.com",
      projectId: "esp32-led-d38bd",
      storageBucket: "esp32-led-d38bd.appspot.com",
      messagingSenderId: "737386905157",
      appId: "1:737386905157:web:fc4e1ffd15a16d4c09ed2c"
    };

// Firebase 초기화
firebase.initializeApp(firebaseConfig);

// 인증과 데이터베이스 참조 생성
const auth = firebase.auth();
const db = firebase.database();
</script>
</head>
<body>
<!-- 차트를 위한 컨테이너 -->
<div>
    <div id="chart_div"></div>
</div>
<div>
    <div id="gauge_div"></div>
</div>
<script type="text/javascript"
        src="https://www.gstatic.com/charts/loader.js"></script>
<script>
    // 현재 차트 패키지 로드
    google.charts.load('current', {
    packages: ['corechart', 'line', 'gauge'],
    });
	    // API가 로드되었을 때 콜백 함수 설정
google.charts.setOnLoadCallback(drawChart);

function drawChart() {
// 기본 값으로 데이터 객체 생성
let data = google.visualization.arrayToDataTable([
['Time', 'Light Sensor'],
["00:00", 0],
]);

let gauge_data = google.visualization.arrayToDataTable([
['Light Sensor'],
[0],
]);

// 제목, 색상 등이 포함된 옵션 객체 생성
let options = {
max: 2048, //4096,
hAxis: {
//textPosition: 'none',
},
vAxis: {

},
};

// 차트 그리기
let chart = new google.visualization.LineChart(
document.getElementById('chart_div')
);
chart.draw(data, options);

let gauge_chart = new google.visualization.Gauge(
    document.getElementById('gauge_div')
);
gauge_chart.draw(gauge_data, options);

// 데이터베이스 경로
var dbPath = 'room1';

// 데이터베이스 참조
var dbRef = firebase.database().ref(dbPath);

// 표시할 최대 데이터 행 수
let maxDatas = 50;

// 최신 측정값 가져와서 차트에 표시 (표시되는 측정값 수는 chartRange 값에 해당)
dbRef.orderByKey().limitToLast(maxDatas).on('child_added', snapshot =>{
var jsonData = snapshot.toJSON(); // 예: {lightsensor: 2502, timestamp:1641317355}

// 값 저장
var lightsensor = Number(jsonData.lightsensor);
var timestamp = epochToDateTime(jsonData.timestamp);

// 차트에 값 표시
if (data.getNumberOfRows() > maxDatas) {
data.removeRows(0, data.getNumberOfRows() - maxDatas);
}
data.addRow([timestamp, lightsensor]);
chart.draw(data, options);

gauge_data.setValue(0, 0, lightsensor);
gauge_chart.draw(gauge_data, options);
});
}
// 에포크 Time을 JavaScript Date 객체로 변환
function epochToJsDate(epochTime){
return new Date(epochTime*1000);
}

// Time을 사람이 읽을 수 있는 형식 (HH:MM)으로 변환
function epochToDateTime(epochTime) {
var epochDate = new Date(epochToJsDate(epochTime));
var dateTime =
("00" + epochDate.getHours()).slice(-2) +
":" +
("00" + epochDate.getMinutes()).slice(-2);
return dateTime;
}
</script>
</body>
</html>

```



























