# 목차
- [1장. 코틀린이란 무엇이며, 왜 필요한가?](https://github.com/pullup-dip-burpee/mighty-online-server/wiki/Kotlin-In-Action#1%EC%9E%A5-%EC%BD%94%ED%8B%80%EB%A6%B0%EC%9D%B4%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B4%EB%A9%B0-%EC%99%9C-%ED%95%84%EC%9A%94%ED%95%9C%EA%B0%80)
- 2장. 
- [3장. 함수 정의와 호출](https://github.com/pullup-dip-burpee/mighty-online-server/wiki/Kotlin-In-Action#1%EC%9E%A5-%EC%BD%94%ED%8B%80%EB%A6%B0%EC%9D%B4%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B4%EB%A9%B0-%EC%99%9C-%ED%95%84%EC%9A%94%ED%95%9C%EA%B0%80)

# 1장 코틀린이란 무엇이며, 왜 필요한가?

## 1.2 코틀린의 주요 특성

- 대상 플랫폼: 서버, 안드로이드 등 자바가 실행되는 모든 곳
    - 웹 앱 백엔드
    - 안드로이드에서 실행되는 모바일 앱
- 정적 타입 지정 언어
    - JVM 에서도 Groovy 나 JRuby 등의 동적 타입 지적 언어가 있음
    - 코틀린 컴파일러에 type inference 기능이 있어서 타입 선언 생략 가능한 경우가 많음
    - 중요한 특성: **nullable type** 지원
    - function type 지원(함수형 프로그래밍)
- 함수형 프로그래밍과 객체지향 프로그래밍
    - 함수형 프로그래밍의 핵심 개념
        - first-class function
            - 함수를 변수에 저장 가능
            - 함수를 인자로 다른 함수에 저장 가능
            - 함수에서 새로운 함수를 만들어서 반환할 수 있음
        - immutability(불변성)
        - 부수효과 없음
            - 순수 함수 사용
    - 함수형 프로그래밍의 장점
        - 간결성(람다식 사용을 통한)
        - safe multithreading
        - 테스트 쉬움(setup code 필요없음)

## 1.3 코틀린 응용

- 코틀린 서버 프로그래밍
    - 기존 자바 라이브러리와 완벽 호환된다
- 코틀린 안드로이드 프로그래밍
    - NPE 가 거의 없기 때문에 앱 신뢰성이 높다

## 1.4 코틀린의 철학

- 실용성: 연구가 아닌 실무를 지향함
- 간결성: 간결해서 가독성이 좋고, getter/setter 등 자바에서 느꼈던 번거로운 게 없다.
- 안전성
    - NullPointerException 방지
    - ClassCastException 방지: type check와 cast 가 한 연산자에 의해 이뤄짐
    
    ```kotlin
    if (value is String)
    	println(value.toUpperCase())
    ```
    
- 상호운용성: 자바와 완벽 호환

## 1.5 코틀린 도구 사용

- 코틀린 컴파일러로 컴파일한 코드는 코틀린 런타임 라이브러리에 의존한다.
- IntelliJ, AndroidStudio 등 툴

# 2장


# 3장 함수 정의와 호출


# 4장

