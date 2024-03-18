# 목차
* 아두이노 IDE 설치
* ESP32 연결
* 코드
* LED 점멸영상
* 에러

# 아두이노 IDE 설치
https://www.arduino.cc/en/software
![](https://user-images.githubusercontent.com/103937366/224275689-4460c223-24cb-41ad-b438-ecc6403670ec.png)


사용자의 컴퓨터 옵션에 따라 선택하여 설치한다.

# ESP32 연결
1. 파일-> 환경설정
2. 추가적인 보드 관리자 URL에 https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json을 입력한다.

![스크린샷(4)](https://github.com/deveio/smart-device/assets/127230290/82b53689-39de-4087-bf41-75b725fb390f)

3. 도구에서 보드 매니저를 선택하여 ESP 32 by Espressif Systems 검색하여 설치한다.

![스크린샷(3)](https://github.com/deveio/smart-device/assets/127230290/d36b191b-e6b7-479b-9e99-97b4ba4049af)

4. 상단 툴 메뉴에서 포트를 설정한다.

DOIT ESP 32 DEVKIT V1을 검색한다.

![스크린샷(5)](https://github.com/deveio/smart-device/assets/127230290/dbbed9e5-951a-4b59-be3b-bd6a9ebefddd)

5. https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads 사이트에 들어가서 cp210 윈도우 드라이버를 설치하고 압축을 풀어준다.

![스크린샷(7)](https://github.com/deveio/smart-device/assets/127230290/2c1c1b10-f742-4edc-8953-3383317d23a6)

6. 장치관리자에 들어가서 cp210x 드라이버를 업데이트 및 내 컴퓨터에서 드라이버 찾아보기를 선택한다.

![스크린샷(8)](https://github.com/deveio/smart-device/assets/127230290/1800f342-6117-4d7f-827f-6f2fcf324e0e)

![스크린샷(9)](https://github.com/deveio/smart-device/assets/127230290/910bfc72-f97a-4a70-8cde-12a4091a936c)

<img width="584" alt="스크린샷(5)" src="https://github.com/deveio/smart-device/assets/127230290/4aad27fa-f190-4b73-80fd-a5d73928fb3f">

7. 컴퓨터와 ESP32연결 및 COM3 포트로 연결한다.

<img width="523" alt="스크린샷(6)" src="https://github.com/deveio/smart-device/assets/127230290/baa88c3b-fb29-405c-92a1-629309f14853">


ESP32 Dev Module을 선택한다.

# 내장 LED 점멸하기

* 코드

<img width="504" alt="스크린샷(4)" src="https://github.com/deveio/smart-device/assets/127230290/44850bda-5e0c-4c81-a5cd-3b9cbe24b3ee">

* LED점멸 영상

https://github.com/deveio/smart-device/assets/127230290/fe1d40e0-4830-4d22-8763-acbba52eb435

# 에러
Silicon Laboratories Inc. - Ports - 11.2.0.167 드라이버를 따로 설치를 안 하여 코드 컴파일 과정에서 계속 에러가 발생하였고 이 드라이버를 설치함과 동시에 ESP32와 맞는 포트도 찾게 되어 에러를 해결할 수 있었다.





