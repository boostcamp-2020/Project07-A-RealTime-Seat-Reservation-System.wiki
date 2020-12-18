# REDIS

## 레디스란 무엇인가??

- NOSQL 데이터베이스
- key-value 데이터베이스
- in-Memory
    - 데이터가 메모리에 상주
    - 빠르게 쓰고 읽을 수 있다.

## 레디스의 용도
- db
- message queue(pub/sub)
- shared memory

## 레디스의 데이터 구조

![](https://i.imgur.com/bFBs7Af.png)

## 레디스 Hash

 key, field, value 로 구성
 
 key - key
 field - sub key
 value - value
 
 ## 레디스를 사용해야 하는 이유
 
 ### 속도
 
 write, read 가 실시간으로 이루어지기 때문에 속도가 빠른 redis가 필요
 
 ### hash 구조
 
 hash 구조를 이용해서 공연별 회차별 좌석 상태를 쉽게 쓰고 읽을 수 있다.
 
 ex) concertId:seatId:seatStatus 로 저장 하면 쉽게 관리 할 수 있다.