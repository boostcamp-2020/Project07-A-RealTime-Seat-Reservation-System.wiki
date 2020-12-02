## 12월 2일 데일리 스크럼

### 어제 한 일
신지연: 회차선택 페이지 구현 완료, apollo-client 셋팅, 결제페이지 생성, 멘토님 리뷰 반영

이국신: canvas 버그 수정, 서버 데이터를 전역으로 관리하도록 변경, 코드 리팩토링

이석현: graphql api 구현 및 명세 작성, socket event 구현 중(잔여석 이벤트, 취소 중 이벤트, 예매 이벤트)

### 공유해야할 것

- 소켓 좌석 데이터를 프론트에서 보낼 때 원본 그 상태로 보내줘도 될듯 ...? 
- 나중에 클래스 별 색깔이 바뀌어도 내가 하는게 좀 더 쉬울듯 

- 선택가능할날짜 -> 회차(id, id2) -> id통해서 Room join 회차선택 컴포넌트에 -> emit room leave(id), room join(id2) SeatStore 에서 on("seatCount")

- 공연이 가지는 클래스 종류 -> 클래스 종류하고 색깔만 DB에서 가져오고 잔여석 세팅은 socket통해 가져와야함

- receiveSeat, receiveCount

### 오늘 할 일
신지연: 잔여석 store 만들기. 관련된 것 연결.

이국신: GraphQL에서 날짜 받아와서 달력에 세팅 날짜별 회차 세팅, URL 주소 하드코딩되어 있는거 리팩토링 하기

이석현: socket event 구현, 명세 작성 
