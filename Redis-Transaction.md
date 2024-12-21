# Redis Transaction

- 기본적으로 RedisTemplate는 스프링 트랜잭션에 관리되는 범위에 포함되지 않습니다.
- `@Transactional` 혹은 `TransactionTemplate`를 사용할 때 RedisTemplate가 Redis 트랜잭션을 사용하도록 하려면 `setEnableTransactionSupport(true)`를 설정하여 각 RedisTemplate에 대한 트랜잭션 지원을 명시적으로 활성화하면 됩니다.
- 이렇게 트랜잭션 지원을 활성화하면, RedisConnection이 ThreadLocal의 지원을 받는 현재 트랜잭션에 바인딩이 됩니다.
- 트랜잭션 오류 없이 완료되면 Redis 트랜잭션은 EXEC와 함께 커밋이 되고 그렇지 않으면 DISCARD로 롤백이 됩니다.
- Redis 트랜잭션은 배치 지향적으로 트랜잭션을 수행할 때만 적용이 되고 진행 중인 트랜잭션 동안 발생하는 명령에 대해서 대기열에 저장이 됩니다.
- Spring Data Redis는 진행 중인 트랜잭션에서 읽기 전용 명령과 쓰기 전용 명령을 구분합니다.
