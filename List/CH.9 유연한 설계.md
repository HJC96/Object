# CH.9 유연한 설계

8장에서 본 방법에 원칙의 이름을 붙인 장으로 이해했다.

## 개방-폐쇄 원칙(OCP)
새 기능은 새 코드로 더하고, 있던 코드는 고치지 않는다. 코드의 의존성은 추상화에 고정하고 실행할 때의 의존성만 바꾸면 된다. 공짜는 아니다. **무엇이 바뀔지** 맞혀야 하고, 틀리면 복잡하기만 하다.

## 만들기와 쓰기 나누기
같은 클래스가 객체를 만들고 쓰기까지 하면 특정 상황에 묶인다.

```java
interface Alarm { void ring(); }
class BellAlarm implements Alarm { public void ring() { System.out.println("따르릉"); } }

// 쓰는 일만 한다
class Morning {
    private final Alarm alarm;
    Morning(Alarm alarm) { this.alarm = alarm; }
    void start() { alarm.ring(); }
}

// 만드는 일만 한다
class MorningFactory {
    Morning create() { return new Morning(new BellAlarm()); }
}
```
`MorningFactory`는 현실에 없는 개념이다. 설계를 위해 만든 객체(Pure Fabrication)다. 현실의 물건만으로 책임을 다 나눌 수 없으면 이렇게 만들어도 된다.

## 의존성 주입
밖에서 만들어 넣어 주는 것이다.

| 방법 | 좋은 점 | 조심할 점 |
|---|---|---|
| 생성자 | 만들어지면 바로 쓸 수 있다 | 인자가 많아지면 책임이 많은지 본다 |
| setter | 도중에 바꿀 수 있다 | 안 부르면 반쯤 만들어진 객체가 된다 |
| 메서드 | 필요한 메서드에만 준다 | 여러 메서드가 쓰면 인자가 반복된다 |

## Service Locator를 조심하기
```java
class Morning {
    private final Alarm alarm = Registry.find(Alarm.class);
}
```
겉으로는 `new Morning()`만 하면 될 것 같지만, 미리 등록하지 않으면 실행하다가 실패한다. 의존성이 숨어 있고, 전역 등록소를 함께 쓰는 테스트끼리 영향을 준다. 필요한 것은 생성자에 드러내는 편이 낫다.

## 의존성 역전 원칙(DIP)
중요한 정책이 세부 구현에 기대지 않게 한다. 위에서 `Morning`과 `BellAlarm`은 모두 `Alarm`에 기댄다. 이때 **`Alarm` 인터페이스를 `Morning` 쪽 패키지에 두면** 정책 쪽만 떼어 다시 쓸 수 있다. 인터페이스는 구현하는 쪽이 아니라 쓰는 쪽의 것이다.

## 유연함이 필요할 때만
유연한 설계는 코드와 실행 모습이 달라 읽기 어렵다. 바뀔 이유가 분명하지 않으면 단순하게 둔다. 그리고 객체를 어떻게 만들지는 책임과 협력이 정해진 다음에 고민한다.
