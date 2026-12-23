# Appendex A_계약에 의한 설계

인터페이스만으로는 "어떤 값을 넣어야 하고 끝나면 무엇이 보장되는지"를 말할 수 없다. 그 약속을 코드로 적는 방법이다.

## 세 가지 약속
| 약속 | 누가 지키나 | 언제 |
|---|---|---|
| 사전조건 | 부르는 쪽 | 메서드에 들어갈 때 |
| 사후조건 | 불린 쪽 | 메서드가 끝날 때 |
| 불변식 | 불린 쪽 | 생성이 끝난 뒤, 공개 메서드의 앞과 뒤 |

사전조건이 깨지면 부른 쪽의 버그, 사후조건이 깨지면 구현의 버그다. **누구 잘못인지** 바로 알 수 있는 것이 가장 큰 장점이라고 느꼈다.

## 직접 만든 예: 물통
```java
class WaterBottle {
    private final int capacity;
    private int amount;

    WaterBottle(int capacity) {
        if (capacity <= 0) throw new IllegalArgumentException("용량은 0보다 커야 한다");
        this.capacity = capacity;
        checkInvariant();
    }

    /** 사전조건: ml > 0, 넘치지 않을 것. 사후조건: 담긴 양이 ml만큼 늘어난다. */
    void pour(int ml) {
        if (ml <= 0 || amount + ml > capacity) {
            throw new IllegalArgumentException("담을 수 없는 양: " + ml);
        }
        int before = amount;

        amount += ml;

        assert amount == before + ml : "사후조건 위반";
        checkInvariant();
    }

    int amount() { return amount; }

    private void checkInvariant() {
        assert amount >= 0 && amount <= capacity : "불변식 위반";
    }
}
```
- 자바에는 계약 문법이 없어 예외와 `assert`로 흉내 냈다. `assert`는 `-ea` 옵션을 줘야 켜진다.
- 부르는 쪽 실수는 늘 막아야 하므로 `assert`가 아니라 예외로 처리했다.
- C#의 Code Contracts처럼 계약을 따로 적는 도구를 쓴 언어도 있다.

## 서브타입이 지킬 계약
부모 자리에 자식을 넣어도 약속이 깨지지 않아야 한다.

| 규칙 | 되는 것 | 안 되는 것 |
|---|---|---|
| 사전조건 | 더 너그럽게 받기 | 더 까다롭게 받기 |
| 사후조건 | 더 강하게 보장하기 | 덜 보장하기 |
| 불변식 | 그대로 지키기 | 깨기 |
| 예외 | 부모가 말한 예외나 그 하위 예외 | 부모에 없던 종류의 예외 |

"100ml 단위로만 받는 물통"은 1ml도 받던 부모보다 까다로워서 서브타입이 아니다.

## 가변성
`Lemon`이 `Fruit`의 서브타입일 때, 그것을 쓰는 타입끼리의 관계다.

| 말 | 뜻 | 자바에서 |
|---|---|---|
| 공변 | 같은 방향으로 바꿀 수 있다 | 반환 타입, `List<? extends Fruit>` |
| 반공변 | 반대 방향으로 바꿀 수 있다 | `Consumer<? super Lemon>` |
| 무공변 | 바꿀 수 없다 | `List<Fruit>`와 `List<Lemon>` |

```java
class Fruit {}
class Lemon extends Fruit {}

class FruitShop { Fruit sell() { return new Fruit(); } }
class LemonShop extends FruitShop {
    @Override Lemon sell() { return new Lemon(); } // 더 좁은 것을 돌려줘도 된다
}

class Juicer {
    void squeezeAll(List<Lemon> lemons, Consumer<? super Lemon> machine) {
        lemons.forEach(machine); // 과일이면 다 되는 기계는 레몬도 된다
    }
}
```
외우는 방법: **돌려주는 것은 좁게, 받는 것은 넓게** 바꿔도 안전하다. 다만 자바는 오버라이딩에서 매개변수 타입을 넓히는 것을 허용하지 않고 오버로딩으로 본다.
