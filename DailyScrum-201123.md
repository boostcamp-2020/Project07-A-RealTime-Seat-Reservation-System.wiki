### BE
- DB + Redis에 데이터 세팅 (석현)
    - ID, 좌표값(x좌표, y좌표, 20씩 차이나도록), 상태, 색깔
    - 상태
        - 예매된 상태    ->   회색
        - 예매 되지 않은 상태   -> 연두색
        - 클릭된 상태   ->  분홍색
        - 취소중인 상태   -> 검정색
        
- 소켓 통신을 통한 Redis 데이터 변경 (석현)
- 회차 id : A
- io.emit('clickSeat', 회차 id, seatId, seatData)
- io.on('receiveData', (seats)=>{

})

- const socket = io(`http://localhost:8080/A`, {
    transports: ["websocket"],
    upgrade: false,
  });


### FE
- socket 패키지 설치 + 통신 확인
- canvas에 좌석 표현하기 (국신)
- 클릭 이벤트 처리 하기 (국신)
- 좌석 선택 페이지 구현, canvas들어가는 부분 빼고 (지연)
    - 페이지가 넘어가면 소켓을 닫아줌