# 목차
- [1장 코틀린이란 무엇이며, 왜 필요한가?](https://github.com/pullup-dip-burpee/mighty-online-server/wiki/Kotlin-In-Action#1%EC%9E%A5-%EC%BD%94%ED%8B%80%EB%A6%B0%EC%9D%B4%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B4%EB%A9%B0-%EC%99%9C-%ED%95%84%EC%9A%94%ED%95%9C%EA%B0%80)
- [2장 코틀린 기초](https://github.com/pullup-dip-burpee/mighty-online-server/wiki/Kotlin-In-Action#2장-코틀린-기초)
- [3장 함수 정의와 호출](https://github.com/pullup-dip-burpee/mighty-online-server/wiki/Kotlin-In-Action#3장-함수-정의와-호출)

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

# 2장 코틀린의 기초

## 2.1 함수와 변수

### Hello, world!

```kotlin
fun main(args: Array<String>) {
    println("Hello, world!")
}
```

- fun 키워드로 함수 호출
- 패러미터는 `이름: 타입` 의 형식을 취함
- 자바와 다르게 모든 함수가 클래스 내에 있어야 할 필요는 없다
- 배열을 클래스처럼 생각한다 `Array<String>`
- ;이 필요없다 개꿀

### 함수

```kotlin
fun max(a: Int, b: Int): Int = if (a > b) a else b
fun max_simple(a: Int, b: Int) = if (a > b) a else b
```

- 리턴 타입은 패러미터 괄호 뒤에 적으면 된다
- 중괄호 대신 expression 하나로 된 함수는 `=` 한 줄로 표현할 수 있다.
- 아래처럼 리턴 타입을 생략하고 써도 알아서 type inference가 된다! 

### 변수

```kotlin
val answer: Int = 42
val question = "Answer to the Ultimate Question of Life, the Universe, and Everything" // String
var yearsToCompute = 7.5e6 // Double
```

- val은 변경 불가능(Immutable)한 reference, 한 번 초기화하면 다시 assign할 수 없지만 아래처럼 초기화를 미루는 것은 가능하다.
```kotlin
val answer: Int
answer = 42
```
- reference는 변경 불가능하지만, 참조가 pointing하는 object 내부의 값은 바뀔 수도 있다.
```kotlin
val intList = arrayListOf(3)
intList.add(5) // 문제없이 실행
```

- var는 변경 가능한 reference, 다른 언어의 일반 변수와 같다. 함수처럼 타입 추론 기능이 있다
- 처음에 val로 선언하고 나중에 바꿀 일이 있을 때 var로 바꾸는 practice를 추천한다

### 문자열 템플릿

```kotlin
fun main(args: Array<String>) {
    val name = if (args.size > 0) args[0] else "World"
    println("Hello, $name!")
}
```
- 문자열 템플릿을 통해서 깔끔하게 문자열 내부에 원하는 포맷을 집어넣을 수 있다
- `$변수명` 형식으로 적으면 끝! ($를 직접 적으려면 `\$` 로 적어야 한다)
- 더 복잡한 형태로 적으려면 중괄호를 이용하면 된다 (예: `${args[0]}`)
- 한국어 string을 쓸 때는 일반 변수명도 중괄호로 감싸야 오류가 안 생긴다...

## 2.2 클래스와 프로퍼티

- 자바 클래스와의 비교

- 자바
```java
public class Person {
    private final String name;
    public Person (String name) {
        this.name = name;
    }
    public String getName() {
        return name;
    }
}
```

- 코틀린
```kotlin
class Person (var name: String) // 한줄잼
val p = Person("Hyeonseok")
p.name = "Hyeonseok Choi"
```
- getter와 setter가 따로 필요없이 바로 프로퍼티에 접근한다.
- 프로퍼티가 val이면 java에 private final에 대응

- custom getter로 property를 만드는 법
```kotlin
class Rectangle (val height: Int, val width: Int) {
    val isSquare: Boolean // 값을 저장하지 않고 getter만 존재 
    get() {
        return height == width
    }
}
```

### 디렉토리와 패키지

```kotlin
package geometry.shapes // 패키지 이름을 선언
import java.util.Random

class Rectangle (val height: Int, val width: Int) {
    val isSquare: Boolean // 값을 저장하지 않고 getter만 존재 
    get() {
        return height == width
    }
}

fun createRandomRectangle() : Rectangle {
    val random = Random()
     return Rectangle(random.nextInt(), random.nextInt())
}
```

이렇게 선언한 패키지를 외부에서 쓰고 싶다면, 

```kotlin
package geometry.example
import geometry.shapes.createRandomRectangle // 요렇게 부르면 된다!
fun main(args: Array<String>) {
    println(createRandomRectangle().isSquare)
}
```

## 2.3 선택 표현과 처리: enum과 when

### enum class 정의

```kotlin
enum class Color {
    RED, ORANGE, YELLOW, GREEN, BLUE, INDIGO, VIOLET
}
```
기본적으로 '클래스'이기 때문에 property와 method를 정의할 수 있다!

```kotlin
enum class Color (
    val r: Int, val g: Int, val b: Int
) {
    RED(255, 0, 0), ORANGE(155, 165, 0),
    ..., VIOLET(238, 130, 238); // semicolon을 사용하는 점에 주목!

    fun rgb() = (r * 256 + g) * 256 + b // example: Color.blue.rgb() = 255
}
```
- enum constant들과 method 사이를 세미콜론으로 구분해주어야 한다!

### when으로 enum maching하기

```kotlin
fun getWarmth(color: Color) = when(color) {
    Color.RED, Color.ORANGE, Color.YELLOW -> "warm"
    Color.GREEN -> "neutral"
    Color.BLUE, Color.INDIGO, Color.VIOLET -> "cool"
}
```
외부에서는 import Color를 통해 `Color.RED` 대신 `RED`를 써도 된다!

### 스마트 캐스트
- if나 when 안에서 자동으로 cond에 따른 타입 캐스팅이 일어난다

```kotlin
interface Expr
class Num(val value: Int): Expr
class Sum(val left: Expr, val right: Expr): Expr

fun eval(e: Expr): Int = when (e) {
    is Num -> e.value // e as Num같은 중복 정의가 필요 없다
    is Sum -> eval(e.left) + eval(e.right) // 여기도 자동으로 e 가 Sum으로 캐스팅된 것을 확인할 수 있다.
    else -> throw IllegalArgumentException("UnkwownExpression")
}
```

- 분기에 따른 결과가 하나 이상의 expression을 필요로 한다면 중괄호로 묶으면 된다.

```kotlin
fun evalWithLog(e: Expr): Int = when (e) {
    is Num -> {
        println("num: ${e.value}")
        e.value
    }
    is Sum -> {
         val left = evalWithLog(e.left)
         val right = evalWithLog(e.right)
         println("sum: $left + $right")
         left + right
    }
    else -> throw IllegalArgumentException("UnkwownExpression")
}
```
## 2.4 iteration through whlie and for loop

- 범위 `1..10`은 1~10을 나타낸다
- 이를 `in` 키워드를 이용해 루프에 적용할 수 있다

```kotlin
fun fizzBuzz(i: Int) = when {
    i % 15 == 0 -> "FizzBuzz"
    i % 3 == 0 -> "Fizz"
    i % 5 == 0 -> "Buzz"
    else -> "$i"
}

for (i in 1..100) {
    println(fizzBuzz(i))
}
// 1 2 Fizz 4 Buzz Fizz 7 ...

for (i in 1 until 100) {
    println(fizzBuzz(i))
}
// same with above except 100 is excluded

for (i in 100 downTo 1 step 2) {
    println(fizzBuzz(i))
} 
// Buzz 98 Fizz 94 92 FizzBuzz ... 
```

- `..`, `until`, `downTo`, `step`을 잘 활용해서 깔쌈한 루프를 만들자!

### `in`키워드의 또 다른 사용법: 범위, 컬렉션의 원소 검사

```kotlin
fun isLetter(c: Char) = c in 'a'..'z' || c in 'A'..'Z'
fun isNotDigit(c: Char) = c !in '0'..'9' // !in 이라서 반대이다
```
- when문에서도 적용 가능하다
```kotlin
fun recognize(c: Char) = when (c) {
    in '0'..'9' -> println("This is digit")
    in 'a'..'z', c in 'A'..'Z' -> println("This is letter")
    else -> "idk"
}
```
## 2.5 예외 처리

- throw가 자바와 다르게 expression이므로 값으로 보낼 수가 있다.



### try, catch, finally
- 자바 스타일로 만든
```kotlin
fun readNumber(reader: BufferedReader): Int? { // BufferedReader는 자바에서 가져온 것이고, Int? 는 nullable이다.
    try {
        val line = reader.readLine()
        return Integer.parseInt(line)
    }
    catch (e: NumberFormatException) {
        return null
    }
    finally {
        reader.close()
    }
}
```
- 자바는 checked exception에 대해 무조건 catch를 하거나 throws를 해야 하지만, 코틀린은 그럴 필요가 없다!
```kotlin
fun readNumber(reader: BufferedReader) {
    val number = try {
        Integer.parseInt(reader.readLine())
    }
    catch (e: NumberFormatException) {
       null
    }
    println(number)
}
```
- 여기도 마지막 expression을 return value로 삼는다!

# 3장 함수 정의와 호출
## 3.1 코틀린에서 컬렉션 만들기

```kotlin
val set = hashSetOf(1, 7, 53)
val list = arrayListOf(1, 7, 53)
val map = hashMapOf(1 to "one", 7 to "seven", 53 to "fifty-three")
```

- 자바 컬렉션을 활용
    - print(set.javaClass) → class java.util.HashSet
    - 자바 코드와 상호작용 쉬움
- 코틀린에서는 자바보다 더 많은 기능 사용 가능
    - 리스트의 마지막 원소, 수 컬렉션 최댓값 등

## 3.2 함수를 호출하기 쉽게 만들기

- 예시: 리스트 원소 모두 출력하기
    - 자바 디폴트 toString은 출력 형식 고정됨
        - 자바 출력 형식 변경 위해선 서드파티 프로젝트 추가 필요
    - 코틀린은 표준 라이브러리에서 형식 지원
- 아래 코드를 개선하기

```kotlin
fun <T> joinToString(
	collection: Collection<T>,
	separator: String,
	prefix: String,
	postfix: String,
): String {
	
	val result = StringBuilder(prefix)
	
	for ((index, element) in collection.withIndex()) {
		if (index > 0) result.append(separator)
		result.append(element)
	}

	result.append(postfix)
	return result.toString()
}
```

- 함수 호출

```kotlin
joinToString(list, "; ", "(", ")")

// (1; 2; 3)
```

### 3.2.1 이름 붙인 인자

- function signature 확인 안 하면 어떤 순서로 호출해야 할지 헷갈림
- 함수 호출 시 인자에 이름 붙이기
    - 호출 시 인자 중 하나라도 이름을 명시하면, 그 뒤에 오는 모든 인자는 이름을 명시해야 함

```kotlin
joinToString(list, separator="; ", prefix="(", postfix=")")

// (1; 2; 3)
```

- **단, 자바로 작성한 코드 호출 시에는 이름 붙인 인자 사용 불가능**
    - 코틀린이 JDK6과 호환되는데, .class 파일에 함수 파라미터 정보 넣는 것은 자바 8부터 지원

### 3.2.2 디폴트 파라미터 값

- 자바 overloading 한 메서드 너무 많아지는 문제
- 코틀린은 파라미터 디폴트 값 지정 가능하므로 오버로딩 상당수 피할 수 있음

```kotlin
fun <T> joinToString(
	collection: Collection<T>,
	separator: String = ", ",
	prefix: String = "",
	postfix: String = "",
): String {
	//생략
}
```

- 함수 호출 시

```kotlin
joinToString(list)
joinToString(list, "; ", "(", ")")
joinToString(list, "; ")
joinToString(list, postfix="*", prefix="+")
```

- 팁: 디폴트 값과 자바
    - 자바에서 코틀린 함수 사용 시 `@JvmOverloads` 어노테이션 사용하면 override된 함수 자동생성

### 3.2.3 정적인 유틸리티 클래스 없애기: 최상위 함수와 프로퍼티

- 예시: JDK Collection 클래스(또는 Util이 이름에 들어가 있는 여러 클래스..)
- 코틀린은 클래스 불필요, 대신 소스 파일 최상위 수준에 위치시키면 됨
- `joinToString` 함수를 strings 패키지에 넣기: join.kt 파일 다음과 같이 작성

```kotlin
// join.kt 파일
package strings

fun joinToString(...): String {...}
```

- 작동원리: 어떻게 코틀린이 join.kt 를 컴파일하나?
    - 자바 아래와 같은 클래스
    
    ```kotlin
    package strings;
    
    public class JoinKt {
    	public static String joinToString(...) {...}
    }
    ```
    
- 팁: 파일에 대응하는 클래스의 이름 변경하기
    - 코틀린 최상위 함수가 포함되는 클래스 이름 바꾸고 싶다면 파일에 `@JvmName` 어노테이션 추가

### 최상위 프로퍼티

- 최상위 함수와 마찬가지로 파일의 최상위 수준에 놓을 수 있음
    - 정적 필드에 저장됨
- 상수 추가할 때 유용함

```kotlin
const val UNIX_LINE_SEPARATOR = "\n"

//자바
public static final String UNIX_LINE_SEPARATOR = "\n";
```

## 3.3 메소드를 다른 클래스에 추가: 확장 함수와 확장 프로퍼티

- 기존 자바 API 재작성 없이 코틀린 기능 사용하고 싶을 때 → 확장 함수
- 확장 함수(extension function): 어떤 클래스의 멤버 메소드인 것처럼 호출할 수 있지만 그 클래스의 밖에서 선언된 함수
    - 자바 말고 groovy 등 다른 JVM 언어에도 적용가능

- 사용법: 추가하려는 함수 이름 앞에 그 함수가 확장할 클래스의 이름 덧붙이기

```kotlin
package strings

fun String.lastChar(): Char = this.get(this.length - 1)
// 일반 메소드처럼 this는 생략가능
```

- receiver type(수신 객체 타입): 확장할 클래스 이름(위의 String)
- receiver object(수신 객체): 확장 함수가 호출되는 대상이 되는 값,객체(위의 this)

```kotlin
>>> println("Kotlin".lastChar())
n

// receiver type: String
// receiver object: "Kotlin"
```

- 확장 함수 안에서는 private, protected member 사용 불가능 → 캡슐화 깨지 않음

### 3.3.1 임포트와 확장 함수

- import 해야 사용 가능
- 아래 3가지 모두 가능

```kotlin
//1번
import strings.lastChar

val c = "Kotlin".lastChar()

//2번
import strings.*

val c = "Kotlin".lastChar()

//3번
import strings.lastChar as last // 이름 충돌 막기 위해 이름 바꿔서 import 가능

val c = "Kotlin".last()
```

### 3.3.2 자바에서 확장 함수 호출

- 내부적으로 확장 함수는 **정적 메소드** (수신 객체를 첫 번째 인자로 받는)라서 확장 함수 호출 시 다른 adapter 객체나 실행 시점 부가 비용이 없음

```java
// 자바에서 호출
// 확장 함수를 StringUtil.kt 파일에 정의한 경우
char c = StringUtilKt.lastChar("Java");
```

### 3.3.3 확장 함수로 유틸리티 함수 정의

```kotlin
fun <T> Collection<T>.joinToString(
	separator: String = ", ",
	prefix: String = "",
	postfix: String = "",
): String {
	
	val result = StringBuilder(prefix)
	
	for ((index, element) in this.withIndex()) {
		if (index > 0) result.append(separator)
		result.append(element)
	}

	result.append(postfix)
	return result.toString()
}
```

- 확장 함수는 정적 메소드 호출에 대한 문법적 편의(syntatic sugar) 일 뿐이라, 클래스가 아닌 더 구체적인 타입도 receiver type으로 지정 가능

### 3.3.4 확장 함수는 오버라이드할 수 없다

- 확장 함수는 정적 메소드와 같은 특징을 가지기 때문
    - 확장 함수는 클래스 밖에 선언됨
- **주의**: 클래스 멤버 함수와 확장 함수 시그니처가 같다면 멤버 함수 호출됨
    - 멤버 변수 우선순위가 더 높음

### 3.3.5 확장 프로퍼티

- 확장 프로퍼티 사용 시 기존 클래스 객체에 대한 프로퍼티 형식 구문으로 API 추가 가능
    - 상태를 지정할 수는 없음
    - 하지만 프로퍼티 문법으로 코드를 더 짧게 작성 가능
    - 기본 getter는 정의해야 함

```kotlin
val String.lastChar: Char
	get() = get(length - 1)
```

## 3.4 컬렉션 처리: 가변 길이 인자, 중위 함수 호출, 라이브러리 지원

- vararg 키워드
- 중위(infix) 함수 호출 구문
- 구조 분해 선언(destructuring declaration)

### 3.4.1 자바 컬렉션 API 확장

- last, max 등은 자바 컬렉션의 확장 함수 사용

### 3.4.2 가변 인자 함수: 인자의 개수가 달라질 수 있는 함수 정의

- `vararg` 키워드 사용한 함수 정의

### 3.4.3 값의 쌍 다루기: 중위 호출과 구조 분해 선언

- `mapOf`

```kotlin
val map = mapOf(1 to "one", 7 to "seven", 53 to "fifty-three")
```

- 중위 호출 예시: `to` 라는 일반 메소드(코틀린 키워드가 아님)
    - 인자가 하나뿐인 일반 메소드나 확장 함수에 중위 호출을 사용할 수 있음
    - to 함수는 Pair 인스턴스 반환
    
    ```kotlin
    1.to("one")
    1 to "one"
    // 간략화한 to 정의: infix fun Any.to(other: Any) = Pair(this, other)
    // 실제로는 제네릭 함수임
    ```
    
- destructing declaraion(구조 분해 선언)
    
    ```kotlin
    val (number, name) = 1 to "one"
    ```
    

## 3.5 문자열과 정규식 다루기

### 3.5.1 문자열 나누기

### 3.5.2 정규식과 3중 따옴표로 묶은 문자열

# 4장

