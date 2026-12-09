# Wind Road: AI 맞춤형 여행 일정 생성 플랫폼

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS-Lambda-FF9900?logo=awslambda&logoColor=white)
![API Gateway](https://img.shields.io/badge/API_Gateway-REST_+_WebSocket-8C4FFF)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?logo=amazondynamodb&logoColor=white)
![Cognito](https://img.shields.io/badge/Cognito-DD344C)
![Gemini](https://img.shields.io/badge/Gemini-2.0_Flash-4285F4?logo=googlegemini&logoColor=white)
![Mapbox](https://img.shields.io/badge/Mapbox_GL-000000?logo=mapbox&logoColor=white)

> 여행 조건을 문장으로 적고 항공편과 숙소를 고르면 Gemini 가 날짜별 일정을 만든다. 만든 일정은 지도 위에서 고치고, 저장하고, 다른 사용자와 공유한다. 백엔드는 AWS 서버리스로 구성했다.

한성대학교 캡스톤 디자인 팀 프로젝트다. 바람길(Wind Road) 팀 다섯 명이 2025년 3월부터 6월까지 만들었다.

바로 가기: [시스템 구성](#3-시스템-구성) · [동작 흐름](#4-동작-흐름) · [화면과 기능](#5-화면과-기능) · [설계 결정](#7-주요-설계-결정) · [문제 해결 사례](#8-문제-해결-사례) · [빠른 시작](#11-빠른-시작) · [모바일 앱 리포지토리](https://github.com/Euno6910/TravelAIPlatform-Mobile)

https://github.com/user-attachments/assets/5641f396-2a19-43d3-aa0b-1a6fcd85c893

<p align="center"><sub>시연 영상. 홈 화면 검색, AI 일정 생성, 플래너 편집, 저장과 공유, 장바구니, 일정 관리, 모바일 앱 순서로 보여 준다. <a href="https://youtu.be/RzQJm9uAX0c">YouTube 에서 보기</a></sub></p>

## 목차

1. [프로젝트 개요](#1-프로젝트-개요)
2. [해결한 문제](#2-해결한-문제)
3. [시스템 구성](#3-시스템-구성)
4. [동작 흐름](#4-동작-흐름)
5. [화면과 기능](#5-화면과-기능)
6. [핵심 기술](#6-핵심-기술)
7. [주요 설계 결정](#7-주요-설계-결정)
8. [문제 해결 사례](#8-문제-해결-사례)
9. [확인한 범위](#9-확인한-범위)
10. [팀과 역할](#10-팀과-역할)
11. [빠른 시작](#11-빠른-시작)
12. [API 엔드포인트](#12-api-엔드포인트)
13. [리포지토리 구조](#13-리포지토리-구조)
14. [문서 지도](#14-문서-지도)
15. [한계와 다음 단계](#15-한계와-다음-단계)

## 1. 프로젝트 개요

| 항목 | 내용 |
| --- | --- |
| 목적 | 항공편, 숙소, 일정을 사이트마다 따로 찾아 맞추는 일을 한 화면에서 끝낸다 |
| 입력 | 요청 문장, 여행 날짜, 인원, 고른 항공편과 숙소, 참고 사진 |
| 출력 | 날짜별 일정(시간, 장소, 주소, 좌표, 소요 시간, 메모)과 지도 경로 |
| 프론트엔드 | React 18(Create React App), React Router, Material UI, Tailwind CSS, AWS Amplify |
| 백엔드 | API Gateway(REST, WebSocket), Lambda(Node.js, Python), SQS, DynamoDB, Cognito |
| AI | Gemini `gemini-2.0-flash` REST API |
| 외부 API | Amadeus Self-Service, Booking.com(RapidAPI), Mapbox GL, Google Maps, open.er-api.com 환율, AWS Translate |
| 배포 | S3 정적 호스팅과 CloudFront |
| 기간 | 2025년 3월 5일 첫 커밋, 2025년 6월 11일 마지막 커밋 |
| 릴리스 | 웹 `v1.0.0.0`, 모바일 앱은 [별도 리포지토리](https://github.com/Euno6910/TravelAIPlatform-Mobile) |

## 2. 해결한 문제

| 문제 | 왜 어려운가 | 답 | 상세 |
| --- | --- | --- | --- |
| 일정 생성이 오래 걸린다 | Gemini 응답을 기다리는 동안 REST 요청이 API Gateway 제한 시간을 넘긴다 | WebSocket 으로 요청을 받고 SQS 뒤의 Lambda 가 생성한 뒤 같은 연결로 결과를 돌려준다 | [4.1](#41-ai-일정-생성) |
| 항공편과 숙소가 일정과 따로 논다 | 도착 시각, 체크인 시각, 공항과 숙소 위치를 모르면 첫날과 마지막 날 일정이 맞지 않는다 | 사용자가 고른 항공편과 숙소를 프롬프트의 제약 조건으로 넣는다 | [6.1](#61-프롬프트-구성) |
| 모델이 JSON 을 깨뜨린다 | 응답이 길면 중간에 잘리거나 마크다운 블록에 싸여 온다 | 읽는 쪽에서 JSON 을 꺼내고, 정리하고, 잘린 부분을 복구한다 | [6.2](#62-gemini-응답-복구) |
| AI 수정이 느리다 | 계획 전체를 다시 보내면 항공편과 숙소 원본 때문에 프롬프트가 커진다 | 일반 일정만 모델에 보내고 항공편과 숙소는 브라우저가 보존한다 | [4.2](#42-ai-일정-수정) |
| 통화가 섞인다 | 호텔 요금이 검색 지역 통화로 온다 | 환율을 받아 원화로 통일하고 한 시간 동안 캐시한다 | [6.4](#64-요금과-이름-통일) |
| 항목 하나가 너무 크다 | 호텔 원본 응답을 그대로 넣으면 DynamoDB 항목 크기 제한에 걸린다 | 항공편과 숙소를 열로 나누고 숙소 데이터를 줄여 저장한다 | [6.3](#63-저장-구조) |

## 3. 시스템 구성

<p align="center"><img src="docs/assets/diagrams/system-architecture.png" alt="시스템 구성도" width="100%"><br><sub>브라우저, 두 종류의 API Gateway, Lambda, DynamoDB, 외부 API 의 연결</sub></p>

| 구성 요소 | 하는 일 | 코드 |
| --- | --- | --- |
| React SPA | 홈, 플래너, 계획 목록, 일정 관리, 장바구니, 마이페이지 화면 | [`src/`](src) |
| 인증 | Cognito 사용자 풀로 이메일 가입과 Google, Facebook 로그인을 처리하고 토큰을 REST 요청에 싣는다 | [`src/services/amplify.js`](src/services/amplify.js), [`src/components/auth/`](src/components/auth) |
| 가입 트리거 | 이메일 인증이 끝난 사용자를 `Users_Table` 에 넣는다 | [`sync-user.js`](serverless/Cognito_Trigger_Lambda/user-sync/sync-user.js) |
| REST Lambda | 계획 저장, 수정, 목록, 조회, 삭제, 결제 표시와 사용자 정보, 항공과 숙소 검색 | [`serverless/API gateway_REST/`](serverless/API%20gateway_REST) |
| WebSocket Lambda | 생성과 수정 요청을 큐에 넣고, 큐를 읽은 Lambda 가 Gemini 를 호출한다 | [`serverless/API gateway_WebSocket/`](serverless/API%20gateway_WebSocket) |
| DynamoDB | `travel-plans`(AI 가 만든 계획), `saved_plans`(사용자가 저장한 계획), `Users_Table` | [6.3](#63-저장-구조) |
| 지도 | Mapbox GL 로 지도와 마커를 그리고, Google Maps 로 대중교통 경로와 장소를 찾는다 | [`MapboxComponent.js`](src/components/MapboxComponent.js) |

<table>
<tr>
<td width="50%"><img src="docs/assets/screens/aws-lambda-list.jpg" alt="Lambda 함수 목록"><br><sub>AWS 콘솔의 Lambda 함수 목록. 기능 하나에 함수 하나를 둔다.</sub></td>
<td width="50%"><img src="docs/assets/screens/aws-websocket-route.jpg" alt="WebSocket 라우트"><br><sub>WebSocket API 의 <code>requestPlanModification</code> 라우트와 연결된 핸들러</sub></td>
</tr>
</table>

## 4. 동작 흐름

### 4.1 AI 일정 생성

<p align="center"><img src="docs/assets/diagrams/plan-generation-sequence.png" alt="AI 일정 생성 순서도" width="100%"><br><sub>요청부터 플래너 화면까지. 점선은 WebSocket 으로 브라우저에 가는 메시지다.</sub></p>

1. 홈 화면에서 요청 문장, 날짜, 인원을 적고 항공편과 숙소를 고른다. 사진을 붙이면 Base64 로 같이 보낸다.
2. [`websocketService.js`](src/services/websocketService.js) 가 WebSocket 을 열고 `createTravelPlan` 액션을 보낸다. 응답이 3분 안에 오지 않으면 대기를 끝낸다.
3. [`requestPlanHandler.py`](serverless/API%20gateway_WebSocket/handler/requestPlanHandler.py) 는 `connectionId` 와 요청 본문을 SQS 에 넣고 `request_received` 를 바로 돌려준다.
4. SQS 가 [`createPlanAsync.py`](serverless/API%20gateway_WebSocket/travel/createPlanAsync.py) 를 깨운다. 이 함수가 프롬프트를 만들어 Gemini 를 호출하고, 단계마다 `status_update` 를 보낸다.
5. 결과를 `travel-plans` 테이블에 `plan-<시각>` 형태의 `planId` 로 저장하고 `plan_created` 메시지에 이동할 주소를 담아 보낸다.
6. 브라우저가 `/planner/<planId>` 로 이동해 계획을 그린다.

### 4.2 AI 일정 수정

플래너 오른쪽 아래의 AI 비서에게 "둘째 날을 느긋하게 바꿔 줘" 같은 문장을 보내면 수정 요청이 간다. 경로는 생성과 같고 라우트와 큐만 다르다([`requestPlanModificationHandler.py`](serverless/API%20gateway_WebSocket/handler/requestPlanModificationHandler.py), [`modifyPlanAsync.py`](serverless/API%20gateway_WebSocket/travel/modifyPlanAsync.py)).

수정 함수는 항공편과 숙소 일정을 뺀 일반 일정만 모델에 보낸다. 돌아온 일정에 브라우저가 가지고 있던 항공편과 숙소를 다시 끼워 넣는다([`useAIMessageHandler.js`](src/pages/TravelPlanner/hooks/useAIMessageHandler.js)). 결과는 `plan_modified`, 실패는 `ai_modification_error` 로 온다.

### 4.3 계획 데이터의 이동

<p align="center"><img src="docs/assets/diagrams/plan-data-lifecycle.png" alt="계획 데이터 흐름" width="100%"><br><sub>AI 가 만든 계획과 사용자가 저장한 계획은 서로 다른 테이블에 있다.</sub></p>

AI 가 만든 초안은 `travel-plans` 에 있고, 사용자가 플래너에서 저장을 눌러야 `saved_plans` 로 들어간다. 저장한 계획만 목록, 공유, 장바구니, 일정 관리에 나타난다.

## 5. 화면과 기능

### 5.1 홈: 검색과 AI 요청

<table>
<tr>
<td width="50%"><img src="docs/assets/screens/home-ai-request.jpg" alt="홈 AI 요청"><br><sub>요청 문장과 사진, 고른 항공편과 숙소가 한 상자에 모인다.</sub></td>
<td width="50%"><img src="docs/assets/screens/home-flight-search.jpg" alt="홈 항공편 검색"><br><sub>항공편 검색 창. 왕복과 편도, 좌석 등급, 직항 여부를 고른다.</sub></td>
</tr>
<tr>
<td><img src="docs/assets/screens/home-stay-search.jpg" alt="홈 숙소 검색"><br><sub>숙소 검색 창. 객실을 펼쳐 침대 구성과 편의 시설을 본다.</sub></td>
<td><img src="docs/assets/screens/home-popular-destinations.jpg" alt="인기 여행지"><br><sub>인기 여행지. Amadeus 의 최다 방문 목적지 응답을 쓴다.</sub></td>
</tr>
<tr>
<td><img src="docs/assets/screens/home-recommended-hotels.jpg" alt="추천 호텔"><br><sub>도시별 추천 호텔</sub></td>
<td><img src="docs/assets/screens/home-tours.jpg" alt="투어와 액티비티"><br><sub>도시별 투어와 액티비티. Amadeus 에서 받아 둔 목록을 정적 데이터로 싣고, 카드를 누르면 예약 페이지로 나간다.</sub></td>
</tr>
</table>

항공편은 여러 편, 숙소는 여러 곳을 담을 수 있다. 다구간 여행이면 구간마다 항공편을 추가한다. 숙소를 고르지 않으면 모델이 날마다 추천 숙소를 일정에 넣는다.

### 5.2 플래너: 일정 편집과 지도

<p align="center"><img src="docs/assets/screens/planner-overview.jpg" alt="플래너 전체 화면" width="100%"><br><sub>왼쪽은 날짜 목록, 가운데는 숙소와 항공편 카드와 일정, 오른쪽은 지도와 경로다.</sub></p>

<table>
<tr>
<td width="50%"><img src="docs/assets/screens/planner-day-route.jpg" alt="하루 경로"><br><sub>하루 일정을 번호 마커와 경로선으로 잇는다. 자동차, 도보, 대중교통을 고른다.</sub></td>
<td width="50%"><img src="docs/assets/screens/planner-all-days-map.jpg" alt="전체 일정 지도"><br><sub>모든 날짜의 일정을 한 지도에 날짜별 색으로 찍는다.</sub></td>
</tr>
<tr>
<td><img src="docs/assets/screens/planner-edit-schedule.jpg" alt="일정 수정"><br><sub>일정 하나의 이름, 주소, 시간, 소요 시간, 메모를 고친다.</sub></td>
<td><img src="docs/assets/screens/planner-route-info.jpg" alt="경로 정보"><br><sub>구간별 이동 안내</sub></td>
</tr>
<tr>
<td><img src="docs/assets/screens/planner-stay-map.jpg" alt="플래너 숙소 검색"><br><sub>플래너 안의 숙소 검색. 결과를 가격, 평점, 거리로 정렬하고 지도에 핀으로 찍는다.</sub></td>
<td><img src="docs/assets/screens/planner-hotel-detail.jpg" alt="호텔 상세"><br><sub>호텔 상세와 객실 선택. 고른 객실이 일정에 들어간다.</sub></td>
</tr>
<tr>
<td><img src="docs/assets/screens/planner-flight-results.jpg" alt="플래너 항공편 검색"><br><sub>플래너 안의 항공편 검색 결과</sub></td>
<td><img src="docs/assets/screens/planner-flight-detail.jpg" alt="항공편 상세"><br><sub>항공편 상세. 구간, 기종, 요금 내역, 수하물을 보여 준다.</sub></td>
</tr>
<tr>
<td><img src="docs/assets/screens/planner-custom-stay.jpg" alt="개인 숙소 추가"><br><sub>검색에 없는 숙소는 직접 적어 넣는다. 주소는 Google Places 로 찾는다.</sub></td>
<td><img src="docs/assets/screens/planner-ai-edit.jpg" alt="AI 수정"><br><sub>AI 비서에게 문장으로 수정을 맡긴다.</sub></td>
</tr>
</table>

일정은 끌어서 순서를 바꾼다(`react-beautiful-dnd`). 숙소를 추가할 때는 기존 숙소와 날짜가 겹치는지, 여행 기간을 벗어나는지 검사한다. 앞 숙소의 체크아웃 날과 다음 숙소의 체크인 날이 같은 것은 허용한다([`accommodationValidation.js`](src/utils/accommodationValidation.js)).

### 5.3 저장, 공유, 장바구니, 일정 관리

<table>
<tr>
<td width="50%"><img src="docs/assets/screens/cart-flights.jpg" alt="장바구니"><br><sub>장바구니. 저장한 계획의 항공편과 숙소를 골라 담는다.</sub></td>
<td width="50%"><img src="docs/assets/screens/cart-payment-done.jpg" alt="결제 완료"><br><sub>상품권 할인을 적용하고 결제를 누르면 계획이 결제 완료 상태가 된다.</sub></td>
</tr>
</table>

<p align="center"><img src="docs/assets/screens/itinerary-weather.jpg" alt="일정 관리" width="100%"><br><sub>일정 관리. 달력에서 여행 기간을 보고, 일정마다 그 시각의 날씨를 붙인다.</sub></p>

- 저장: 새 계획은 [`save_web.mjs`](serverless/API%20gateway_REST/travel/save_web/save_web.mjs), 이미 저장한 계획의 변경은 [`changePlanFunction.mjs`](serverless/API%20gateway_REST/travel/change/changePlanFunction.mjs) 가 맡는다.
- 공유: 계획에 상대의 이메일을 적으면 그 사용자의 목록에 계획이 나타난다. 공유받은 사용자는 일정을 고칠 수 있지만 공유 설정 변경과 삭제는 소유자만 한다.
- 결제: 실제 결제 대행사와 연결하지 않았다. [`updatePaidPlanFunction.mjs`](serverless/API%20gateway_REST/travel/updatepaid/updatePaidPlanFunction.mjs) 가 `paid_plan` 값을 바꿔 결제 완료로 표시한다.
- 일정 관리: 결제한 계획을 달력과 날짜 탭으로 보여 주고 날씨를 조회해 붙인다([`ItineraryManager.js`](src/pages/ItineraryManager.js)).

### 5.4 모바일 앱

<p align="center"><img src="docs/assets/screens/mobile-screens.jpg" alt="모바일 앱 화면" width="100%"><br><sub>모바일 앱. 시작 화면, 대화형 일정 생성, 일정 상세와 날씨</sub></p>

모바일 앱은 [TravelAIPlatform-Mobile](https://github.com/Euno6910/TravelAIPlatform-Mobile) 에 있다. 웹과 같은 계정과 DynamoDB 테이블을 쓰고, 이 리포지토리의 [`serverless/API gateway_REST/mobile/`](serverless/API%20gateway_REST/mobile) Lambda 를 호출한다.

## 6. 핵심 기술

### 6.1 프롬프트 구성

[`createPlanAsync.py`](serverless/API%20gateway_WebSocket/travel/createPlanAsync.py) 는 프롬프트를 아래 순서로 조립한다.

| 구획 | 내용 |
| --- | --- |
| 항공편 | 고른 항공편의 출발, 도착 시각과 공항. 여러 편이면 순서대로 모두 넣고, 첫날은 도착 뒤부터, 마지막 날은 출발 전까지만 일정을 잡게 한다 |
| 숙소 | 고른 숙소의 이름, 주소, 체크인과 체크아웃. 고르지 않았으면 날마다 추천 숙소를 넣으라고 지시한다 |
| 요청 | 사용자의 문장, 날짜, 인원 |
| 사진 | 붙인 사진을 `inline_data` 로 같이 보내고, 사진에 나온 장소나 분위기를 참고하게 한다 |
| 규칙 | 실제로 있는 장소만 쓸 것, 하루를 관광지와 식당 순서로 짤 것, 관광지에는 호텔과 지하철역과 항공 일정을 넣지 말 것 |
| 출력 형식 | 날짜별 일정 JSON 예시 |

생성 설정은 `temperature` 0.3, `maxOutputTokens` 8192 다. 수정 함수는 계획 전체를 다시 받아야 해서 32768 로 올렸다. 호출 제한 시간은 둘 다 120초다.

### 6.2 Gemini 응답 복구

모델 응답은 그대로 `travel-plans` 에 저장하고, 읽을 때 [`load_web.mjs`](serverless/API%20gateway_REST/travel/load_web/load_web.mjs) 가 해석한다.

1. `extractGeminiJsonData` 가 응답 텍스트에서 마크다운 JSON 블록을 찾는다. 없으면 첫 중괄호부터 마지막 중괄호까지를 잘라 낸다.
2. `cleanJsonString` 이 파싱을 막는 문자를 정리한다.
3. 그래도 실패하면 `recoverPartialJson` 이 잘린 응답에서 닫히지 않은 괄호를 닫아 읽을 수 있는 날짜까지 살린다.

### 6.3 저장 구조

| 테이블 | 키 | 담는 것 |
| --- | --- | --- |
| `travel-plans` | `planId` | 모델 응답 원문(`plan_data`), `flight_info_1..N`, `accmo_info_1..N`, `is_round_trip` |
| `saved_plans` | `user_id` + `plan_id` | 사용자가 고친 일정, 항공편과 숙소 열, `shared_email`, `paid_plan` |
| `Users_Table` | 사용자 식별자 | 이름, 이메일, 연락처 등 프로필 |

<p align="center"><img src="docs/assets/screens/aws-dynamodb-travel-plans.jpg" alt="travel-plans 테이블" width="90%"><br><sub><code>travel-plans</code> 테이블. 항공편과 숙소가 번호 붙은 열로 나뉘어 있다.</sub></p>

항공편과 숙소를 `flight_info_1`, `accmo_info_2` 처럼 열로 나눈 것은 다구간 항공편과 여러 숙소를 받으면서 항목 하나의 크기를 줄이기 위해서다. `save_web.mjs` 는 저장 전에 숙소 데이터를 줄인다. 객실 사진은 2장, 편의 시설은 5개, 설명은 200자까지만 남긴다. 그 뒤 항목 크기가 DynamoDB 제한인 400KB 를 넘으면 저장하지 않고 오류를 돌려준다.

권한은 Lambda 안에서 확인한다. `changePlanFunction.mjs` 는 요청자가 소유자인지, `shared_email` 에 든 사용자인지 보고 바꿀 수 있는 필드를 나눈다. `deletePlanFunction.mjs` 는 소유자가 아니면 403 을 돌려준다.

### 6.4 요금과 이름 통일

- 호텔 검색 Lambda([`SearchHotelsByCoordinates.mjs`](serverless/API%20gateway_REST/Booking-com/SearchHotelsByCoordinates.mjs))는 open.er-api.com 에서 원화 기준 환율을 받아 요금을 원화로 바꾼다. 환율은 한 시간 동안 캐시한다.
- 공항 정보 Lambda([`GetAirportInfo.mjs`](serverless/API%20gateway_REST/amadeus/GetAirportInfo/GetAirportInfo.mjs))는 자주 쓰는 공항의 한국어 이름을 표로 가지고 있고, 표에 없는 이름은 AWS Translate 로 번역한다.
- 프론트엔드의 axios 클라이언트에는 재시도 인터셉터가 있다. 계획 저장, 변경, 읽기 요청은 실패하면 1초 간격으로 두 번까지 다시 보낸다([`api.js`](src/services/api.js)).

## 7. 주요 설계 결정

| 결정 | 버린 대안 | 얻은 것 | 치른 대가 |
| --- | --- | --- | --- |
| 일정 생성을 WebSocket 과 SQS 로 비동기 처리 | REST 요청 하나로 Gemini 응답까지 기다리기 | 긴 생성 작업도 끊기지 않고, 진행 상태를 화면에 보낼 수 있다 | 핸들러, 큐, 작업 Lambda 로 함수가 늘고 연결 관리가 필요하다 |
| AI 초안과 저장본을 다른 테이블에 둠 | 테이블 하나에 상태 값으로 구분 | 저장하지 않은 초안이 목록과 공유에 섞이지 않는다 | 읽는 Lambda 와 형식이 둘로 나뉜다 |
| 새 저장과 변경을 다른 Lambda 로 분리 | 저장 Lambda 하나가 모든 경우 처리 | 권한 검사와 부분 수정 로직이 저장 로직과 얽히지 않는다 | 프론트엔드가 경우에 따라 호출할 주소를 골라야 한다 |
| 지도는 Mapbox, 경로와 장소는 Google Maps | Google Maps 하나로 통일 | 국내에서 제한되는 Google 지도 기능을 피하면서 대중교통 경로와 장소 검색은 쓴다 | 지도 SDK 두 개를 같이 싣는다 |
| 항공은 Amadeus, 숙소는 Booking.com | 한 공급자로 통일 | 항공편 상세와 객실 단위 숙소 정보를 모두 얻는다 | 응답 형식과 통화, 시간대가 달라 변환 코드가 필요하다 |
| 인프라를 AWS 콘솔에서 직접 구성 | SAM 템플릿으로 관리 | 다섯 명이 함수를 각자 빠르게 고치고 배포했다 | 인프라가 코드로 남지 않아 같은 환경을 다시 만들기 어렵다 |
| 공유를 이메일 기준 권한으로 구현 | 여러 사용자의 동시 편집 | Lambda 와 테이블 열 하나로 끝난다 | 같은 계획을 동시에 고치면 나중에 저장한 쪽이 남는다 |

## 8. 문제 해결 사례

주간 보고서에 기록한 문제 가운데 코드에 흔적이 남은 것을 골랐다.

| 증상 | 근본 원인 | 조치 |
| --- | --- | --- |
| AI 일정 생성 요청이 시간 초과로 실패 | Gemini 호출이 REST API 의 응답 제한 시간보다 길다 | 12주차에 WebSocket API, SQS, 비동기 Lambda 구조로 옮겼다 |
| 큐로 옮긴 뒤에도 AI 수정이 느림 | 수정 요청에 항공편과 숙소 원본이 통째로 실려 프롬프트가 컸다 | 일반 일정만 보내고 나머지는 브라우저가 보존하게 바꿨다 |
| 항공편과 숙소의 시각이 계획 날짜와 어긋남 | Amadeus 와 Booking.com 이 주는 시각이 현지 시간인지 표준시인지 가리지 않고 날짜로 바꿨다 | API 마다 기준을 확인하고, 날짜 문자열을 로컬 시간대 기준으로 읽는 변환 코드를 넣었다([`accommodationValidation.js`](src/utils/accommodationValidation.js) 등) |
| Amadeus 운영 키를 받지 못함 | 공급자 쪽 문제로 운영 환경 신청이 막혔다 | RapidAPI 의 Booking.com 과 AeroDataBox 를 대안으로 붙여 봤다. 8주차에 Amadeus 운영 키가 나와 항공은 Amadeus 로 돌아왔고 숙소는 Booking.com 을 유지했다 |
| SAM 배포가 S3 의존성 오류로 실패 | 스택 하나에 서로 참조하는 리소스가 몰려 있었다 | 스택을 나눠 해결했다. 이후 콘솔 수정과 템플릿이 어긋나 콘솔 구성으로 다시 정리했다 |
| 다구간 여행을 저장하지 못함 | 항공편과 숙소가 각각 한 칸이었다 | `flight_info_N`, `accmo_info_N` 열로 나누고 프롬프트에 다구간 규칙을 넣었다 |
| 숙소를 고르지 않으면 일정에 숙소가 빠짐 | 프롬프트가 고른 숙소만 다뤘다 | 숙소가 없을 때 날마다 추천 숙소를 넣게 하고, 직접 입력하는 개인 숙소 기능을 더했다 |
| 모바일 앱의 Cognito 계정 연동이 계속 실패 | Cognito 설정을 콘솔에서 직접 고쳐야 했고, 앱 코드가 웹 코드와 한 리포지토리에 섞여 있었다 | 앱을 별도 리포지토리로 나누고 모바일용 Lambda 를 따로 두었다 |

## 9. 확인한 범위

자동화한 테스트는 없다. 동작은 시연 시나리오를 따라 손으로 확인했다. 시연 영상에 담긴 장면은 아래와 같다.

| 순서 | 장면 | 확인한 기능 |
| --- | --- | --- |
| 1 | 홈: 투어와 인기 여행지 | Amadeus 응답을 카드로 표시 |
| 2 | 홈: 항공편과 숙박편 검색 | 검색, 선택, 여러 건 추가 |
| 3 | 홈: AI 여행 추천 | 요청 전송, 대기 화면, 플래너로 이동 |
| 4 | 플래너: AI 가 만든 코스 | 날짜별 일정과 지도 경로 |
| 5 | 플래너: 일정 편집 | 순서 바꾸기, 수정, 삭제, 날짜 추가 |
| 6 | 플래너: 숙박편과 항공편 추가 | 플래너 안 검색과 일정 반영 |
| 7 | 플래너: 저장 | `saved_plans` 저장 |
| 8 | 일정 목록 | 조회와 삭제 |
| 9 | 플래너: 저장한 코스 수정 | 다시 열어 고치고 AI 수정 요청 |
| 10 | 플래너: 공유 | 다른 계정에서 공유받은 계획 열기 |
| 11 | 장바구니 | 상품 선택, 할인, 결제 완료 표시 |
| 12 | 일정 관리 | 결제한 계획과 날씨 표시 |
| 13 | 모바일 앱 | 일정 조회, 날씨, 일정 내용 공유 |

올려 둔 영상에서는 회원 가입과 로그인 장면을 잘라 냈고, 공유 화면의 이메일 주소를 가렸다.

## 10. 팀과 역할

| 이름 | 역할 |
| --- | --- |
| 최진우 (팀장) | 항공편과 숙박 기능(백엔드 로직과 배포, UI, 외부 API 연동), DB 설계와 구축, AI 모듈, 프론트엔드 배포(S3, CloudFront) |
| 민동현 | 숙박과 지도 기능(백엔드 로직과 배포, UI, 외부 API 연동) |
| 이은호 | 모바일 앱 개발, 백엔드 로직과 배포 |
| 유관호 | 콘텐츠와 항공편 기능(백엔드 로직과 배포, UI, 외부 API 연동) |
| 황지환 | AI 모듈, 서버 데이터 구조 설계, DB 설계와 구축, 백엔드 로직과 배포 |

## 11. 빠른 시작

### 프론트엔드

Node.js 20 이상이 필요하다.

```bash
git clone https://github.com/jinw00ch01/TravelAIPlatform.git
cd TravelAIPlatform
npm install
npm start        # http://localhost:3000
npm run build    # build/ 폴더 생성
```

루트에 `.env` 를 만들고 아래 값을 채운다. 값은 각자 만든 AWS 리소스와 API 키로 넣는다.

```env
REACT_APP_API_URL=                # REST API Gateway 스테이지 주소
REACT_APP_REGION=                 # 예: ap-northeast-2
REACT_APP_USER_POOL_ID=
REACT_APP_USER_POOL_CLIENT_ID=
REACT_APP_IDENTITY_POOL_ID=
REACT_APP_OAUTH_DOMAIN=           # Cognito 호스팅 UI 도메인
REACT_APP_REDIRECT_SIGN_IN=
REACT_APP_REDIRECT_SIGN_OUT=
REACT_APP_MAPBOX_API_KEY=
REACT_APP_GOOGLE_MAPS_API_KEY=
REACT_APP_SKIP_AUTH=false         # true 면 로그인 없이 화면만 확인한다
```

WebSocket 주소는 [`websocketService.js`](src/services/websocketService.js) 에 적혀 있다. 다른 환경에 올리면 이 값을 바꾼다.

### 백엔드

백엔드는 템플릿 없이 AWS 콘솔에서 구성했다. 같은 환경을 만들려면 아래 순서를 따른다.

1. Cognito 사용자 풀을 만들고 가입 확인 트리거에 `sync-user.js` 를 연결한다.
2. DynamoDB 테이블 `travel-plans`, `saved_plans`, `Users_Table` 을 만든다.
3. `serverless/` 아래 함수를 하나씩 Lambda 로 올린다. `.mjs` 와 `.js` 는 Node.js, `.py` 는 Python 런타임을 쓴다. 외부 패키지(`axios` 등)는 함께 압축하거나 레이어로 올린다.
4. 함수마다 환경 변수를 넣는다. Gemini 키, Amadeus 키, RapidAPI 키, SQS 큐 주소, 테이블 이름이 필요하다.
5. REST API 에 [12장](#12-api-엔드포인트)의 리소스를 만들고 Cognito 권한 부여자를 붙인다.
6. WebSocket API 에 생성과 수정 라우트를 만들어 핸들러에 연결하고, SQS 큐 두 개를 만들어 각각 `createPlanAsync`, `modifyPlanAsync` 의 트리거로 건다.

### 배포

`npm run build` 로 만든 `build/` 폴더를 S3 버킷에 올리고 CloudFront 배포의 원본으로 지정한다. 단일 페이지 앱이라 CloudFront 오류 응답을 `index.html` 로 돌려야 새로 고침에서 경로가 깨지지 않는다.

## 12. API 엔드포인트

REST API 의 스테이지 주소 뒤에 붙는 경로다. 프론트엔드가 실제로 부르는 것만 적었다.

| 경로 | 메서드 | 하는 일 | Lambda |
| --- | --- | --- | --- |
| `/travel/load_web` | POST | AI 가 만든 계획 읽기 | `load_web.mjs` |
| `/travel/save` | POST | 새 계획 저장 | `save_web.mjs` |
| `/travel/change` | POST | 저장한 계획의 일정, 공유, 결제 표시 변경 | `changePlanFunction.mjs` |
| `/travel/checklist` | POST | 내 계획과 공유받은 계획 목록 | `checkListFunction.mjs` |
| `/travel/checkplan` | POST | 계획 한 건 또는 여러 건 조회 | `checkPlanFunction.mjs` |
| `/travel/deleteplan` | POST | 계획 삭제(소유자만) | `deletePlanFunction.mjs` |
| `/user/mypage` | GET | 내 정보 조회 | `MyPageUserFunction.mjs` |
| `/user/profile` | PUT | 내 정보 수정(DynamoDB 와 Cognito 를 같이 고친다) | `UpdateUserFunction.mjs` |
| `/user/deleteUserProfile` | DELETE | 탈퇴와 내 계획 삭제 | `deleteUserProfile.mjs` |
| `/amadeus/FlightOffersSearch` | POST | 항공편 검색 | `FlightOffersSearch.mjs` |
| `/amadeus/Airport_CitySearch` | GET | 공항과 도시 검색 | `Airport_CitySearch.mjs` |
| `/amadeus/GetAirportInfo` | GET | 공항 이름과 위치 | `GetAirportInfo.mjs` |
| `/amadeus/Flight_Most_Traveled_Destinations` | POST | 인기 목적지 | `Flight_Most_Traveled_Destinations.mjs` |
| `/amadeus/Tours_and_Activities` | POST | 투어와 액티비티 | `Tours_and_Activities.mjs` |
| `/booking-com/SearchHotelsByCoordinates` | POST | 좌표 주변 호텔과 객실 | `SearchHotelsByCoordinates.mjs` |
| `/weatherAPI` | POST | 좌표의 날씨 예보 | 리포지토리에 없음 |

WebSocket API 의 메시지는 아래와 같다.

| 방향 | `action` | 뜻 |
| --- | --- | --- |
| 브라우저에서 서버로 | `createTravelPlan`, `requestPlanModification` | 생성 요청, 수정 요청 |
| 서버에서 브라우저로 | `request_received`, `modification_request_received` | 큐에 넣었다 |
| 서버에서 브라우저로 | `status_update` | 진행 단계 안내 |
| 서버에서 브라우저로 | `plan_created`, `plan_modified` | 결과 |
| 서버에서 브라우저로 | `error`, `ai_modification_error` | 실패 |

## 13. 리포지토리 구조

```
TravelAIPlatform/
├── public/                         정적 파일과 홈 화면 그림
├── src/
│   ├── App.js                      라우트 정의
│   ├── pages/
│   │   ├── HomePage.js             홈 (검색, AI 요청)
│   │   ├── HomePage/               항공편과 숙소 검색 창, 여행 정보 구역
│   │   ├── TravelPlanner/          플래너 (components, hooks, utils)
│   │   ├── ListPage.js             저장한 계획 목록
│   │   ├── ItineraryManager.js     일정 관리
│   │   └── MyPage.js               마이페이지
│   ├── components/                 지도, 장바구니, 인증, 공통 UI
│   ├── services/                   api.js, websocketService.js, amplify.js
│   ├── utils/                      날짜, 항공편 표시, 숙소 날짜 검사
│   └── data/                       도시별 정적 콘텐츠
├── serverless/
│   ├── API gateway_REST/
│   │   ├── travel/                 계획 저장, 변경, 조회, 삭제, 결제 표시
│   │   ├── user/                   사용자 조회, 수정, 탈퇴
│   │   ├── amadeus/                항공편, 공항, 인기 목적지, 투어
│   │   ├── Booking-com/            호텔 검색
│   │   └── mobile/                 모바일 앱용 생성, 읽기, 저장
│   ├── API gateway_WebSocket/
│   │   ├── handler/                요청을 큐에 넣는 핸들러
│   │   └── travel/                 Gemini 를 부르는 비동기 Lambda
│   └── Cognito_Trigger_Lambda/     가입 확인 트리거
└── docs/assets/                    README 그림과 다이어그램 원본
```

## 14. 문서 지도

| 문서 | 내용 |
| --- | --- |
| [`src/pages/TravelPlanner/README.md`](src/pages/TravelPlanner/README.md) | 플래너 모듈 구조 |
| [`src/pages/TravelPlanner/components/README.md`](src/pages/TravelPlanner/components/README.md) | 플래너 화면 컴포넌트 |
| [`src/pages/TravelPlanner/hooks/README.md`](src/pages/TravelPlanner/hooks/README.md) | 플래너 커스텀 훅 |
| [`src/utils/ACCOMMODATION_VALIDATION_README.md`](src/utils/ACCOMMODATION_VALIDATION_README.md) | 숙소 날짜 검사 규칙과 예시 |
| [`docs/assets/diagrams/`](docs/assets/diagrams) | 이 문서의 다이어그램 원본(`.mmd`) |

## 15. 한계와 다음 단계

- 인프라가 코드로 남아 있지 않다. Lambda 설정, API Gateway 리소스, 권한을 콘솔에서 만들었기 때문에 템플릿(SAM, CDK)으로 옮겨야 같은 환경을 다시 세울 수 있다.
- 자동화한 테스트가 없다. 프롬프트 조립, JSON 복구, 권한 검사처럼 입력과 출력이 분명한 함수부터 단위 테스트를 붙일 수 있다.
- 공유는 이메일 기준 권한이고 동시 편집은 지원하지 않는다. 두 사람이 같은 계획을 고치면 나중에 저장한 내용이 남는다.
- 결제는 완료 표시만 한다. 실제 결제와 예약 확정은 연결하지 않았다.
- 날씨 Lambda 의 코드는 리포지토리에 없다.
- 홈 화면의 일부 콘텐츠는 API 호출 비용 때문에 정적 데이터로 넣었고, 마이페이지의 예약 내역은 개발용 더미 데이터다.
- React Query 는 의존성과 Provider 만 있고 실제 요청은 axios 로 직접 보낸다.
- 배포 주소는 CloudFront 기본 도메인을 썼다.

## 라이선스와 연락처

ISC. 팀명은 바람길(Wind Road)이고, 문의는 herofactorycjw1998@gmail.com 으로 받는다.
