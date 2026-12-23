# CH.11 합성과 유연한 설계

| | 상속 | 합성 |
|---|---|---|
| 정해지는 때 | 컴파일할 때 | 실행할 때 |
| 기대는 것 | 부모의 구현 | 상대의 인터페이스 |
| 바꾸기 | 어렵다 | 객체를 바꿔 끼운다 |

## 10장의 문제를 합성으로 고치기
```java
class WaitingLine {
    private final List<String> names = new ArrayList<>();
    void join(String name) { names.add(name); }
    String next() { return names.remove(0); }
}
```
이제 끼어들기 메서드가 없다. 원래 인터페이스를 그대로 유지하면서 기능만 얹고 싶으면, 같은 인터페이스를 구현하고 받은 요청을 안쪽 객체에 넘긴다(포워딩).

```java
interface Basket { void put(String item); void putAll(List<String> items); }

class LoggedBasket implements Basket {
    private final Basket inner;
    private int logged;
    LoggedBasket(Basket inner) { this.inner = inner; }

    public void put(String item) { logged++; inner.put(item); }
    public void putAll(List<String> items) { logged += items.size(); inner.putAll(items); }
    int logged() { return logged; }
}
```
`inner`가 안에서 `put`을 부르든 말든 두 번 세지 않는다.

함께 고쳐야 하는 문제는 합성으로도 다 없어지지 않는다. 그래도 고칠 곳이 감싼 클래스 안으로 모인다.

## 조합이 폭발하는 문제
음료 2종에 "포장비", "쿠폰"을 순서까지 바꿔 가며 붙인다고 하자. 상속으로 하면 `PackedTea`, `CouponTea`, `PackedCouponTea`, `CouponPackedTea`처럼 조합마다 클래스가 생기고, 음료가 하나 늘면 그만큼 또 는다.

합성은 조각만 만들고 실행할 때 조립한다.

```java
interface Price { int of(int cups); }

record BasePrice(int perCup) implements Price {
    public int of(int cups) { return perCup * cups; }
}

record WithPacking(Price next) implements Price {
    public int of(int cups) { return next.of(cups) + 300 * cups; }
}

record WithCoupon(Price next, int percent) implements Price {
    public int of(int cups) { return next.of(cups) * (100 - percent) / 100; }
}
```
```java
Price tea = new BasePrice(3_000);
new WithPacking(new WithCoupon(tea, 10)).of(2); // 할인 후 포장비: 6000
new WithCoupon(new WithPacking(tea), 10).of(2); // 포장비까지 할인: 5940
```
부르는 쪽은 `Price`에게 묻기만 하므로 몇 겹인지 모른다. 새 조각은 클래스 하나면 된다. 대신 코드만 봐서는 실제 조립 모양을 알 수 없다.

## 믹스인
클래스를 만들 때 코드 조각을 섞어 넣는 방법이다. 스칼라의 트레이트가 대표적이다.

```scala
trait Price { def of(cups: Int): Int }
class Tea extends Price { def of(cups: Int) = cups * 3000 }

trait Packing extends Price {
  abstract override def of(cups: Int) = super.of(cups) + 300 * cups
}

val packedTea = new Tea with Packing
```
- 상속의 `super`는 부모가 정해져 있지만, 트레이트의 `super`는 **무엇에 섞이느냐**에 따라 달라진다.
- 여러 개를 섞으면 순서를 한 줄로 세우고(선형화), 오른쪽에 적은 것부터 실행한다.
- 그래서 문법은 상속 같지만 쓰임은 합성에 가깝다.
- 자바에는 없는 기능이라 개념만 정리했다. 이 스칼라 코드는 실행해 보지 않았다.
