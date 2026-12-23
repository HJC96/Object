# CH.12 다형성

상속은 코드를 물려받으려고 쓰는 것이 아니라 **같은 메시지에 답하는 타입을 묶으려고** 쓴다. 이 장은 그때 메서드를 어떻게 찾는지에 대한 이야기다.

## 다형성의 종류
| 종류 | 예 |
|---|---|
| 오버로딩 | `print(int)`, `print(String)` |
| 강제 | `"수량 " + 3`에서 3이 문자열이 됨 |
| 매개변수(제네릭) | `List<T>` |
| 포함(서브타입) | 같은 메시지에 객체마다 다르게 답함. 보통 말하는 다형성 |

## 직접 만든 예: 걸음 수 기록
```java
class StepLog {
    protected final List<Integer> steps;
    StepLog(List<Integer> steps) { this.steps = steps; }

    String summary() { return title() + ": " + total() + "걸음"; }
    String title() { return "기록"; }
    int total() { return steps.stream().mapToInt(Integer::intValue).sum(); }
}

class WeeklyLog extends StepLog {
    WeeklyLog(List<Integer> steps) { super(steps); }
    @Override String title() { return "이번 주"; }
    String summary(int goal) { return summary() + (total() >= goal ? " (달성)" : ""); }
}
```
```java
StepLog log = new WeeklyLog(List.of(4000, 7000));
log.summary(); // 이번 주: 11000걸음
```

### 데이터로 보면
`WeeklyLog` 인스턴스 안에는 부모의 필드(`steps`)도 들어 있다.

### 행동으로 보면
메서드는 인스턴스마다 복사되지 않고 클래스에 하나만 있다. 객체는 자기 클래스를 가리키고, 클래스는 부모를 가리킨다. 이 길을 따라 메서드를 찾는다.

## 메서드를 찾는 순서
1. 객체를 만든 클래스에서 찾는다.
2. 없으면 부모로 올라가며 찾는다.
3. 끝까지 없으면 오류다. 자바는 컴파일할 때, 동적 언어는 실행할 때 알게 된다.

변수의 타입이 아니라 **실제 객체의 클래스**에서 시작한다. 그래서 `StepLog` 변수여도 `WeeklyLog.title()`이 불린다.

## this는 출발점을 다시 정한다
`summary()`는 부모에 있지만, 그 안의 `title()`은 `this.title()`이다. `this`는 여전히 `WeeklyLog` 객체라 **처음부터 다시** 찾는다. 부모 코드를 읽을 때 "이 메서드가 자식 것일 수도 있다"고 생각해야 하는 이유다.

| | 찾기 시작하는 곳 |
|---|---|
| `this` | 실제 객체의 클래스 (실행할 때 정해짐) |
| `super` | 이 코드가 적힌 클래스의 부모 (컴파일할 때 정해짐) |

`super.x()`는 "부모의 x를 실행"이 아니라 "부모부터 찾기 시작"이다. 할아버지에 있는 메서드가 실행될 수도 있다.

## 오버라이딩과 오버로딩
오버라이딩은 부모 메서드를 가리지만, 오버로딩은 함께 있다. 자바는 부모와 자식에 걸친 오버로딩을 허용한다. C++은 자식에 같은 이름이 있으면 부모의 같은 이름을 모두 숨긴다.

## 위임과 포워딩
상속은 `this`를 부모 코드까지 자동으로 넘기는 구조로 볼 수 있다. 직접 하면 이렇다.

```java
interface Named { String title(); }

class SummaryWriter {
    // 위임: 원래 객체(self)를 함께 넘겨서, 다시 물을 때 그 객체에게 묻는다
    String write(Named self, int total) { return self.title() + ": " + total + "걸음"; }
}

class MonthlyLog implements Named {
    private final SummaryWriter writer = new SummaryWriter();
    public String title() { return "이번 달"; }
    String summary(int total) { return writer.write(this, total); }
}
```
| | 원래 객체를 넘기나 | 목적 |
|---|---|---|
| 위임 | 넘긴다 | 상속처럼 동작을 이어 간다 |
| 포워딩 | 안 넘긴다 | 일만 맡긴다 |

자바스크립트는 클래스 대신 객체끼리 `prototype` 연결로 이 위임을 한다. 다형성에 꼭 클래스 상속이 필요한 것은 아니라는 예다.
