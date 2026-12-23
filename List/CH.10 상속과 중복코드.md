# CH.10 상속과 중복코드

## 중복인지 아는 방법
모양이 같다고 중복이 아니다. **요구사항 하나가 바뀔 때 함께 고쳐야 하면** 중복이다.

## 상속으로 중복을 없애면 생기는 일

### 1. 부모의 속을 알아야 한다
```java
class Tea {
    int price(int cups) { return cups * 3_000; }
}

class IcedTea extends Tea {
    // 부모가 "잔 수 × 가격"으로 계산한다는 것을 알고 있어야 쓸 수 있다
    @Override int price(int cups) { return super.price(cups) + cups * 500; }
}
```
나중에 `Tea.price`에 "5잔 이상이면 얼음 추가 무료"가 들어가면 `IcedTea`도 고쳐야 한다. `super`를 부를수록 단단히 묶인다. 부모를 조금 고쳤는데 자식이 깨지는 것을 취약한 기반 클래스 문제라고 한다.

### 2. 필요 없는 메서드까지 물려받는다
```java
class WaitingLine extends ArrayList<String> {
    void join(String name) { add(name); }
    String next() { return remove(0); }
}

WaitingLine line = new WaitingLine();
line.join("하늘");
line.add(0, "새치기"); // 줄 서기 규칙이 깨진다
```
자바 표준 라이브러리의 `Stack`이 `Vector`를, `Properties`가 `Hashtable`을 상속한 것도 같은 문제다.

### 3. 부모가 자기 메서드를 부르는 방식에 영향을 받는다
```java
class Basket {
    protected int count;
    void put(String item) { count++; }
    void putAll(List<String> items) { for (String item : items) put(item); }
}

class LoggedBasket extends Basket {
    int logged;
    @Override void put(String item) { logged++; super.put(item); }
    @Override void putAll(List<String> items) { logged += items.size(); super.putAll(items); }
}
```
두 개를 `putAll`하면 `logged`는 4가 된다. 부모의 `putAll`이 `put`을 부르고, 그 `put`은 자식 것이기 때문이다. 부모의 문서에 없는 내부 방식이 결과를 바꾼다.

### 4. 함께 고치게 된다
부모에 필드가 생기면 그 필드를 써야 하는 자식의 메서드도 같이 바뀐다.

## 그래도 상속을 쓴다면: 추상화에 기대게 하기
다른 부분만 메서드로 뽑고, 같은 부분을 부모로 올린다. 구체 클래스를 상속하지 말고 둘 다 추상 클래스를 상속한다.

```java
abstract class Beverage {
    final int price(int cups) {
        int total = 0;
        for (int i = 0; i < cups; i++) total += pricePerCup();
        return total;
    }
    protected abstract int pricePerCup();
}

class HotTea extends Beverage { protected int pricePerCup() { return 3_000; } }
class ColdTea extends Beverage { protected int pricePerCup() { return 3_500; } }
```
- 자식은 `pricePerCup`이라는 약속만 안다.
- 부모의 합계 방식이 바뀌어도 자식은 그대로다.
- 다만 부모에 필드가 생기면 자식 생성자는 여전히 바뀐다. 상속의 결합은 완전히 없어지지 않는다.

코드를 다시 쓰는 것이 목적이면 다음 장의 합성이 더 낫다.
