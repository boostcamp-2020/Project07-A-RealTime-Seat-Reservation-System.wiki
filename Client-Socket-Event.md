# Client socket event
## 공연을 선택할 때
~~~
const socket = io(`http://localhost:8080/A`, {
    transports: ["websocket"],
    upgrade: false,
  });
~~~

## 좌석 선택 페이지 접속
~~~
socket.emit("joinRoom", 회차별ID)
~~~

## 좌석 선택, 취소 이벤트
~~~
socket.emit("clickSeat", 회차별ID, 좌석ID, 좌석DATA)
~~~

## 좌석 유효시간 만료 이벤트
~~~
socket.on("expireSeat", function(data))

data = 좌석ID
~~~

## DATA 받기
~~~
socket.on("receiveData",function(data))

data {
    seats: [seat]
    counts: [count]
}

seat {
    id
    class
    name
    point: {x,y}
    status
    color
}

count {
    class
    count
}
~~~

