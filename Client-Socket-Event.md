# Client socket event
## 웹 소켓 접속
~~~
const socket = io(`http://localhost:8080/A`, {
    transports: ["websocket"],
    upgrade: false,
  });
~~~

## 회차를 선택할때 
~~~
//이미 참가한 룸이 있으면 leave 후 join
socket.emit("leaveCountRoom", scheduleID)
socket.emit("joinCountRoom", scheduleID)
~~~

## 잔여석을 보고 싶을 때
~~~
socket.on("receiveCount", (data)=> {})

data {
  counts: [count]
}

count {
  class
  count
}
~~~

## 좌석 선택 페이지 접속
~~~
socket.emit("joinBookingRoom", scheduleID)
~~~

## 좌석 선택 페이지 나갈 때
~~~
socket.emit("leaveBookingRoom", scheduleID)
~~~

## 좌석 선택, 취소 이벤트
~~~
socket.emit("clickSeat", scheduleID, 좌석DATA)
~~~

## 좌석 DATA 받기
~~~
socket.on("receiveSeat",function(data))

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
~~~

## 예매 취소 중
~~~
socket.emit("willCancelBooking", scheduleId, [좌석DATA])
~~~

## 예매 취소 중을 취소
~~~
socket.emit("notCancelBooking", scheduleId, [좌석DATA])
~~~

## 예매 취소
~~~
socket.emit("cancelBooking", scheduleId, [좌석DATA])
~~~

## 예매하기
~~~
socket.emit("bookSeat", scheduleId, [좌석DATA])
~~~


