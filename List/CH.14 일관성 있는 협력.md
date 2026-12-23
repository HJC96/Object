# CH.14 일관성 있는 협력

비슷한 기능은 비슷한 모양으로 만들어야 한다. 하나를 이해하면 나머지도 이해할 수 있고, 새 기능을 어디에 넣을지 고민하지 않아도 된다.

## 일관성이 없으면
포인트 적립 규칙을 급한 대로 하나씩 만들었다고 하자.

- 요일 규칙: 요일 목록과 비율 목록을 따로 들고 순서로 맞춘다.
- 금액 규칙: `if`를 길게 이어 붙인다.
- 등급 규칙: 상속으로 만든다.

각각은 돌아간다. 하지만 네 번째 규칙을 만들 때 무엇을 따라 할지 모르고, 하나를 읽어도 다른 것을 이해하는 데 도움이 안 된다.

## 두 가지 지침
1. 바뀌는 것과 안 바뀌는 것을 나눈다.
2. 바뀌는 것을 감춘다.

모든 규칙은 "**조건에 맞으면 비율만큼 적립한다**"로 말할 수 있다. 안 바뀌는 것은 이 문장이고, 바뀌는 것은 조건이다.

```java
record Purchase(int amount, DayOfWeek day, String grade) {}

// 바뀌는 것
interface Condition { boolean matches(Purchase purchase); }

record OnDay(DayOfWeek day) implements Condition {
    public boolean matches(Purchase p) { return p.day() == day; }
}
record AtLeast(int amount) implements Condition {
    public boolean matches(Purchase p) { return p.amount() >= amount; }
}
record HasGrade(String grade) implements Condition {
    public boolean matches(Purchase p) { return p.grade().equals(grade); }
}

// 안 바뀌는 것
record PointRule(Condition condition, int percent) {
    int pointsFor(Purchase p) {
        return condition.matches(p) ? p.amount() * percent / 100 : 0;
    }
}

class PointPolicy {
    private final List<PointRule> rules;
    PointPolicy(List<PointRule> rules) { this.rules = rules; }
    int pointsFor(Purchase p) { return rules.stream().mapToInt(r -> r.pointsFor(p)).sum(); }
}
```
새 규칙은 `Condition` 하나를 만드는 일이 된다. 따라 할 모양이 정해져 있어 **다르게 만들기가 더 어렵다.** 조건이 없는 규칙도 `p -> true`로 같은 틀에 넣는다. 조금 어색해도 모양을 맞추는 쪽이 낫다.

## 캡슐화는 데이터 숨기기보다 넓다
| 감추는 것 | 예에서 |
|---|---|
| 데이터 | `rules` 필드 |
| 메서드 | 비공개 메서드 |
| 객체 | `PointRule`이 `Condition`을 품은 것 |
| 서브타입 | `PointRule`은 어떤 조건인지 모른다 |

뒤의 둘을 함께 쓰는 것이 협력을 일관되게 만드는 흔한 방법이다. 바뀌는 부분으로 타입 계층을 만들고, 안 바뀌는 부분이 그것을 품는다.

## 어떻게 찾아가나
처음부터 보이지 않는다. 비슷한 기능이 두세 개 쌓였을 때 공통 문장을 찾고, 새 요구가 틀에 맞지 않으면 틀을 고친다. 이런 틀이 널리 쓰이면 패턴이 된다.
