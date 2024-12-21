# Spring Data Redis 

```
2024-12-22T04:03:11.226+09:00  INFO 6982 --- [           main] .RepositoryConfigurationExtensionSupport : Spring Data Redis - Could not safely identify store assignment for repository candidate interface com.example.aniwhere.application.anime.repository.AnimeRepository; If you want this repository to be a Redis repository, consider annotating your entities with one of these annotations: org.springframework.data.redis.core.RedisHash (preferred), or consider extending one of the following types with your repository: org.springframework.data.keyvalue.repository.KeyValueRepository
```

- 오류의 원인은 Spring Data Redis가 AnimeRepository 인터페이스를 Redis 저장소로 인식하지 못한다는 것입니다.
