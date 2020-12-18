실시간 data를 레디스로 관리하니 redis 의 기능을 이용해 여러 기능들을 만들 수 있었다.

# REDIS WATCH 를 이용한 동시 클릭 방지
## REDIS TRANSACTION

Redis 에서 MULTI, EXEC, DISCARD, WATCH 는 Transaction 의 기반이 되는 Command 들이다.

이들은 command 들을 그룹 단위로 실행할 수 가 있다.

1 .Transaction 에서 모든 Command 들은 순차화되어 순서대로 실행된다. 

다른 사용자의 요청은 기존에 실행되고 있던 Redis transaction 중간에 실행될 수 없다. 

즉, Redis 에서 Transaction 은 단일 isolated 작업으로써 실행된다는 점이 보장된다.

Redis transaction 은 모든 Command 들을 처리 또는 수행하지 않음으로써 Atomic 을 보장한다.

`EXEC` Command 는 Transaction 의 실행 시작을 의미한다. client 가 `MULTI` Command 를 호출하기 이전에 서버에 대한 연결이 끊어지면 Transaction context 내의 작업들이 하나도 수행되지 않는다. 

대신 `EXEC` Command 가 호출이 된다면, 모든 작업들은 수행된다. append-only 파일을 사용할 때 Redis 는 단일 write 

2. 시스템 호출을 사용하여 디스크에 Transaction 을 기록한다. 

그러나 Redis server 가 고장나거나 system 관리자에 의해 종료되는 발생하기 힘든 경우가 일어났을 때에는 일부 작업들만이 기록될 수도 있다. 

Redis 는 재시작할 때에 이러한 비정상적인 상황들을 감지하고, error 와 함께 종료된다. 

redis-check-aof tool 을 사용하면 server 가 다시 시작될 수 있도록 부분적으로 기록된 작업들을 지움으로써 error 상황을 해결할 수 있다.

### REDIS WATCH

WATCH 된 키는 변경 사항을 감지하기 위해 모니터 된다. 

EXEC 명령 전에 하나 이상의 감시 키가 수정되면 전체 트랜잭션이 중단되고 

EXEC 는 트랜잭션이 실패했음을 알리기 위해 Null 응답을 반환합니다.

~~~
client.watch("anyKey")
client.multi().set("anyKey", "anyValue").exec() // ->[[Error|null, any]]
~~~

이렇게 작성하여 테스팅 했을 때 동시에 접근 했을 때 watch를 통해 방지를 할 수 있었다.

redis transaction 에 좋은 글을 보고 싶으면,

![Redis Transaction](https://dark0096.github.io/redis/2018/10/27/redis-transaction.html)

참고하자!

# REDIS PUB / SUB 을 이용한 좌석 취소
... 나중에 업로드 예정