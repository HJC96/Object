# CH.2 객체지향 프로그래밍

## 클래스보다 객체가 먼저
어떤 클래스를 만들지보다, 어떤 객체들이 무엇을 주고받는지를 먼저 생각한다. 클래스는 비슷한 객체를 묶어 적은 결과다.

## 안과 밖을 나누기
- 밖에 여는 것: 퍼블릭 인터페이스
- 안에 숨기는 것: 구현 (상태, 비공개 메서드)

나눠 두면 쓰는 사람은 인터페이스만 알면 되고, 만든 사람은 안쪽을 마음 놓고 바꿀 수 있다.

## 직접 만든 예: 공방 수업 수강료
```java
interface PriceRule { int apply(int basePrice, int headCount); }

class GroupRule implements PriceRule {
    public int apply(int basePrice, int headCount) {
        int total = basePrice * headCount;
        return headCount >= 4 ? total - 10_000 : total;
    }
}

class RegularRule implements PriceRule {
    public int apply(int basePrice, int headCount) { return basePrice * headCount; }
}

class Workshop {
    private final int basePrice;
    private final PriceRule rule;

    Workshop(int basePrice, PriceRule rule) {
        this.basePrice = basePrice;
        this.rule = rule;
    }

    int tuitionFor(int headCount) { return rule.apply(basePrice, headCount); }
}
```

## 여기서 확인한 개념
| 개념 | 예에서 |
|---|---|
| 메시지 | `Workshop`이 `rule`에게 `apply`를 부탁하는 것 |
| 메서드 | 받은 쪽에서 실제로 실행되는 코드 |
| 다형성 | 같은 `apply`인데 규칙마다 다르게 답한다 |
| 동적 바인딩 | 어떤 `apply`를 실행할지 실행 중에 정해진다 |
| 업캐스팅 | `PriceRule` 자리에 `GroupRule`을 넣는 것 |

코드에는 `Workshop`이 `PriceRule`만 안다고 적혀 있지만, 실행하면 `GroupRule`과 일한다. **코드의 의존성과 실행할 때의 의존성이 다르다.** 이 차이가 클수록 바꾸기는 쉽고, 코드만 보고 따라가기는 어렵다.

## 상속과 합성
- 코드를 물려받으려고 쓰는 상속은 부모의 속사정에 묶인다.
- 위 예처럼 객체를 필드로 두고 부탁하는 합성은 인터페이스만 알면 되고 실행 중에 바꿀 수도 있다.
- 상속은 **같은 메시지에 답하는 타입을 묶을 때** 쓴다.

## 헷갈렸던 말
- 오버라이딩: 부모 메서드를 같은 이름, 같은 매개변수로 다시 정의
- 오버로딩: 이름은 같고 매개변수가 다른 메서드를 여러 개 두기
