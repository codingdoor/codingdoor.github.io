---
title: "ApplicationContext"
date: 2026-05-26 22:28:00 +0900
categories: [spring]
tags: [java, spring]
---



# 1. ApplicationContext

spring 어플리케이션 안에서 객체를 만들고, 연결하고, 관리하는 "스프링 컨테이너"


# 2. 일반 java에서의 예시

```java
MarketPricePort marketPricePort = new BrandMarketPriceAdapter();  
MarketPriceService service = new MarketPriceService(marketPricePort);
```

개발자가 일일이 객체를 연결하고 만듭니다.

그럼? 복잡해진다.
**객체 생성 순서나 의존성 연결, 테스트, 객체교체 등**이 어려워집니다.

그래서

# 3. Spring에서 ApplicationContext

```java
@Service
public class MarketPriceService {
    private final MarketPricePort marketPricePort;

    public MarketPriceService(MarketPricePort marketPricePort) {
        this.marketPricePort = marketPricePort;
    }
}
```

```java
@Component
public class UpbitMarketPriceAdapter implements MarketPricePort {
}
```

이러면 Spring 어플리케이션 시작 시점에 객체 생성과 관리를 담당하게 됩니다.

***즉, ApplicationContext  안에 Spring이 관리하는 객체들이 들어 있습니다.***

이것을 = ***Bean***

# 4. ApplicationContext와 Bean의 관계

```text
ApplicationContext
 ├── marketPriceService Bean
 ├── upbitMarketPriceAdapter Bean
 ├── orderService Bean
 ├── riskService Bean
 ├── redisAdapter Bean
 └── postgresRepositoryAdapter Bean
```
Spring 프로젝트가 실행되면 ApplicationContext가 만들어지고, 그 안에 Bean들이 등록됩니다.

그리고 어떤 Bean이 다른 Bean을 필요로 하면 Spring이 자동으로 연결합니다.

