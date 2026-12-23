# Appendex B_타입 계층의 구현

타입은 개념이고 클래스는 타입을 만드는 방법 중 하나다. 같은 타입을 여러 방법으로 만들 수 있다. 악기 소리를 예로 정리했다.

## 한눈에 비교
| 방법 | 좋은 점 | 아쉬운 점 |
|---|---|---|
| 구체 클래스 상속 | 바로 재사용 | 부모 구현에 묶인다 |
| 인터페이스 | 여러 타입이 될 수 있다 | 공통 코드를 둘 곳이 마땅치 않다 |
| 추상 클래스 | 공통 흐름을 모은다 | 상속은 하나만 된다 |
| 인터페이스 + 추상 클래스 | 둘의 장점 | 파일이 는다 |
| 덕 타이핑 | 선언 없이 된다 | 실행해야 오류를 안다 (동적 언어) |
| 믹스인, 디폴트 메서드 | 코드 조각을 섞는다 | 상태를 갖기 어렵거나 충돌을 풀어야 한다 |

## 인터페이스
```java
interface Playable { String play(); }
interface Portable { int weightInGrams(); }

record Ukulele(int weightInGrams) implements Playable, Portable {
    public String play() { return "띵가"; }
}
record Piano() implements Playable {
    public String play() { return "딩동"; }
}
```
- 한 클래스가 여러 타입이 될 수 있다. (우쿨렐레는 연주도 되고 들고 다닐 수도 있다)
- 상속 관계가 없는 클래스들이 한 타입이 될 수 있다.

## 추상 클래스
연주 순서가 같고 소리만 다르면 흐름을 부모에 둔다.

```java
abstract class Instrument {
    final String perform() { return tune() + " " + sound(); }
    protected String tune() { return "(조율)"; }
    protected abstract String sound();
}

class Violin extends Instrument {
    protected String sound() { return "끼잉"; }
}
```
구체 클래스 상속보다 나은 점은 부모와 자식이 모두 추상 메서드라는 약속에 기댄다는 것이다.

## 둘을 함께: 골격 구현
타입은 인터페이스로 정의하고, 겹치는 코드는 추상 클래스로 돕는다.

```java
interface Performer { String perform(); }

abstract class AbstractPerformer implements Performer {
    public String perform() { return "인사, " + act(); }
    protected abstract String act();
}

class Drummer extends AbstractPerformer {
    protected String act() { return "두둥"; }
}

// 다른 부모가 있어도 인터페이스를 직접 구현하면 된다
class SingingRobot extends Thread implements Performer {
    public String perform() { return "삐리리"; }
}
```
쓰는 쪽은 `Performer`만 본다. 자바의 `List`와 `AbstractList`가 이런 관계다.

## 덕 타이핑
"오리처럼 울면 오리로 본다." 선언이 아니라 할 줄 아는 행동으로 타입을 정한다.

```python
class Kettle:
    def play(self):
        return "삐이"

class Guitar:
    def play(self):
        return "챙"

for thing in [Kettle(), Guitar()]:
    print(thing.play())
```
자바는 같은 메서드가 있어도 인터페이스를 선언하지 않으면 같은 타입이 아니다. C++ 템플릿은 컴파일할 때 덕 타이핑처럼 검사한다.

## 디폴트 메서드
```java
interface Tunable {
    int pitch();
    default boolean isInTune() { return pitch() == 440; }
}
```
이미 많은 곳에서 구현한 인터페이스에 메서드를 더하려고 생긴 기능이다. 필드를 가질 수 없고, 도우미로 쓰는 메서드까지 공개되기 쉬워서 추상 클래스를 완전히 대신하지는 못한다.

## 꼭 기억할 것
위 방법으로 만들었다고 저절로 서브타입이 되지는 않는다. 쓰는 쪽의 기대(LSP)를 지키는 것은 만드는 사람의 몫이다.
