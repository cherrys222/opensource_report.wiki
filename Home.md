# 오픈소스 소프트웨어 프로젝트
## JAVA SWING을 이용한 TV화면 표시 및 관리
## 목차
- 개요
- 주요기능 요약 및 구현내용
- 개발환경
- 오픈소스 활용 출처(주소)

## 개요
* Java siwng을 이용하여 TV화면 표시 및 관리를 하는 프로그램

## 주요기능 요약 및 구현내용

### **[채널 검색 후, 채널 표시 및 동시송출(PIP:Picture in Picture)]**
* [좌] 파일안에 포함된, Knalscan.csv 파일에서 채널을 스캔한 후, [우]저장된 채널(이미지)을 표출하고 있는 소스내용이다.
* [우] PIP의 활성화 여부를 확인하여 작은화면에 따로 채널을 표시한다.

![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA1MjlfMjU2/MDAxNDk1OTk1NTg3Njcx.9FE5aosimNngluDUs436KTlAoa8mm7P1hO3rXnCMFm8g.AP01NxjxJjWqmxlWGS5VqXA-29J8u1SmkGYSG87Hi-Qg.JPEG.cherrys222/%EC%82%AC%EC%A7%841.jpg?type=w740)

### **[TV화면(메인화면)구성]**
* 각종 채널에 따른 채널을 표시하여 보여준다.

![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA1MjlfMTIg/MDAxNDk1OTk1NTg3Nzg5.6n6v3gUWPokRsuGN0LEDwtllFtpIbpN41WncDDqsv8Ag.97lgrhXlILx5ioGnpOBG9a5OvjkUOGLRtP2wo-bDVYog.JPEG.cherrys222/%EC%82%AC%EC%A7%842.jpg?type=w740)

### **[컨트롤러기능(줌인/아웃,레코딩,볼륨조절,현재시간표시)]**

![](http://cafefiles.naver.net/MjAxNzA1MjlfMTM5/MDAxNDk1OTk1NTg3OTQ2.LpSSMTQ96aH72UHnV4eNputJDDDIWc2FufD3JFu3E6Eg.7Z_203ZX9WnCcgdf2e22kXWQRFpDU5QpGDnFN4SUxgQg.JPEG.cherrys222/%EC%82%AC%EC%A7%843.jpg)

* [줌] Display의 사이즈의 변화를 주어 zoom기능을 활성화한 내용이다.
* [레코딩] timer 소스를 사용하여, 시간을 표시하고 레코딩의 시작과 종료를 표시한다.
* [볼륨] slider를 사용하여 bar를 만들고, slider의 value를 가져와 label에 표시하여 볼륨조절 및 볼륨이 표시된다.
* [현재시간표시] timer 소스를 사용하여 현재의 시/분/초를 계산해 현재시간을 알려주는 기능이다.

### **[옵션(화면비율조정,즐겨찾기,프로필관리)]**

![](http://cafefiles.naver.net/MjAxNzA1MjlfMjYw/MDAxNDk1OTk1NTg4MDQz.I-b9QVg8pPaUOs1hrri7HM9N7CwPvABLDjDHL4y_4aQg.T5y5aaz1FZjsaqHwIswoWS9rF2TxzDvAN0iDxjo-0K4g.JPEG.cherrys222/%EC%82%AC%EC%A7%844.jpg)

* [화면비율조정] 4:3,16:9,2,35:1로 Display의 사이즈에 변화를 주어 화면비율기능을 활성화한 내용이다.
* [즐겨찾기] 자신이 원하는 채널을 등록하여, 최상단에 표시하도록 하는 기능이다.
* [프로필관리] 각 프로필마다 다른 설정으로, 각각의 설정을 개별화시킨 내용이다.

### **[기타]**

* [기본값복원] 모든 설정을 원래상태(기존)로 되돌리는 기능이다.
* [음소거] Button을 이용하여 Mute상태를 자유롭게 활성/비활성화가 가능하다.
* [이전버튼] 이전에 선택한 채널로 돌아갈 수 있는 기능이다.
* [채널순서변경] 자신이 원하는대로 자유롭게 채널의 순서를 변경하여 적용시킬 수 있다.

## 개발환경

### **[개발은 java eclipse로 swing을 이용하여 개발을 진행하였으며, 오픈소스를 사용했습니다.]**

![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA1MjlfMjgy/MDAxNDk1OTk2NjQyNzg2.2mwc2tti4MD7o4QgTkbePxUOWeACY2t9LaVq-tGJy1Yg.c174mEsVAKnuWI-IavEJok_HHwrANly8IcWoQ6FWSqsg.JPEG.cherrys222/%EB%A9%94%EC%9D%B8.jpg?type=w740)

![](https://cafeptthumb-phinf.pstatic.net/MjAxNzA1MjlfNTYg/MDAxNDk1OTk1NTg4MTE5.O8e7P0NrXbYkMPwp3e9uY4rkEFxZJei32TED7wPl0KMg.YMBUdSSJxKZjZmJ-c22xeMoAb64NTfx1q7g3MrTTv0og.JPEG.cherrys222/%EC%82%AC%EC%A7%845.jpg?type=w740)

* **[프로그램 개발에 사용된 소스의 양]**

## 문서링크
[Home](https://github.com/cherrys222/opensource_report)
[OpenSource](https://github.com/loaded02/TV_RemoteControl)

## 문의
### e-mail
- cherrys222@naver.com
### development
- 대구대학교 류경민,이형진

Copyright(c) 2017 By RyuKyeongMin All rights Reserved.