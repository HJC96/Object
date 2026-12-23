# CH.1 객체, 설계

## 알게 된 것
- 모듈은 잘 돌아가야 하고, 고치기 쉬워야 하고, 읽는 사람이 이해할 수 있어야 한다. 돌아가기만 하는 코드는 셋 중 하나만 한 것이다.
- 고치기 어려운 이유는 대개 **남의 속사정을 너무 많이 알기 때문**이다.
- 해결은 데이터를 가진 객체에게 그 데이터를 쓰는 일도 맡기는 것이다.

## 직접 만든 예: 세탁소
사장이 손님 지갑과 세탁기 속까지 다 만지는 코드다.

```java
class Laundry {
    void accept(Customer customer, Machine machine) {
        if (customer.getWallet().getCash() >= machine.getPrice()) {
            customer.getWallet().setCash(customer.getWallet().getCash() - machine.getPrice());
            machine.getDrum().add(customer.getClothes());
        }
    }
}
```
손님이 카드로 내기 시작하면 세탁소 코드를 고쳐야 한다. 손님 일인데 세탁소가 바뀐다.

```java
class Laundry {
    void accept(Customer customer, Machine machine) {
        customer.pay(machine.price());
        machine.load(customer.handOverClothes());
    }
}

class Customer {
    private int cash;
    private final List<String> clothes;

    Customer(int cash, List<String> clothes) {
        this.cash = cash;
        this.clothes = clothes;
    }

    void pay(int amount) {
        if (cash < amount) throw new IllegalStateException("잔액 부족");
        cash -= amount;
    }

    List<String> handOverClothes() { return clothes; }
}
```
이제 결제 방법이 바뀌어도 `Customer`만 고친다.

## 용어
| 말 | 내 말로 |
|---|---|
| 캡슐화 | 바뀔 만한 것을 객체 안에 넣어 밖에서 모르게 하는 것 |
| 결합도 | 남이 바뀔 때 나도 바뀌어야 하는 정도. 낮을수록 좋다 |
| 응집도 | 한 객체가 관련 있는 일만 하는 정도. 높을수록 좋다 |

## 절차지향과 객체지향
처리하는 코드와 데이터가 다른 곳에 있으면 절차지향, 같은 곳에 있으면 객체지향에 가깝다. 책임이 한 곳에 몰려 있는지, 나뉘어 있는지로 봐도 된다.

## 설계는 주고받기다
세탁기에게 가격 계산까지 맡기면 세탁기는 스스로 일하지만, 할인 규칙을 알아야 하니 의존성이 하나 는다. 모든 것을 좋게 하는 답은 없고, 앞으로 무엇이 바뀔지를 보고 고른다.
