정리할 내용!
# Computer Science

## Operating System

### 페이지 교체 알고리즘 (page replacement)
메모리가 부족하면 현재 할당된 페이지를 새로운 페이지를 할당하기 위해 주기적으로 페이지를 교체하는 알고리즘

#### LRU (Least Recently Used)
가장 오랫동안 사용하지 않은 것을 제거하는 알고리즘

## Network

### CORS
처음 전송되는 리소스의 도메인과 다른 도메인으로부터 리소스가 요청될 경우 해당 리소스는 *cross-origin HTTP* 요청에 의해 요청됩니다. 보안상의 이유로 브라우저들은 스크립트 내에서 초기화 되는 cross-origin HTTP를 제한합니다. 예를 들어, XMLHttpRequest는 same-origin 정책을 따르기에 자신과 동일한 도메인으로 http요청을 보내는 것만 가능했는데 CORS는 웹 서버에게 보안 cross-domain 데이터 전송을 활성화하는 cross-domain 접근 제어권을 부여하여 CORS를 사용합니다. 웹 브라우저가 사용하는 정보를 읽을 수 있도록 허가된 출처 집합을 서버에 알려주도록 허용하는 HTTP 요청 헤더를 추가하여 사용합니다.
[출처](https://developer.mozilla.org/ko/docs/Web/HTTP/Access_control_CORS)

## Database

## Software Engineering

# Algorithm

# Programming

# Technology

### GraphQL
GraphQL은 API를 위한 쿼리 언어이고 타입 시스템을 사용하는 쿼리를 실행하는 서버 런타임입니다. 특정 데이터베이스나 스토리지 엔진에 종속되지 않습니다. 필요한 데이터만 fetch하기 때문에 overtech, undertetch를 걱정할 필요가 없습니다.