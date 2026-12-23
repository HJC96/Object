# Appendex C_동적인 협력, 정적인 코드

| 모델 | 담는 것 |
|---|---|
| 동적 모델 | 실행 중인 객체와 그 협력 |
| 정적 모델 | 코드에 적힌 타입과 관계 |

실제로 일하는 것은 객체인데 우리가 쓰는 것은 코드다. **객체들이 어떻게 협력할지 먼저 정하고, 그것을 잘 담는 코드를 고른다.** 반대로 하면 현실의 분류표를 옮긴 코드가 된다.

## 1. 행동이 구조를 정한다
"전기자전거는 자전거다"만 보면 상속이 자연스럽다. 그런데 하려는 일이 "충전소가 모두 충전한다"라면 필요한 구분은 충전할 수 있는지다. 일반 자전거는 빠지고, 오히려 전동 킥보드와 한 묶음이 된다.

```java
interface Chargeable { void charge(); }
class ElectricBike implements Chargeable { public void charge() { } }
class ElectricScooter implements Chargeable { public void charge() { } }
```

## 2. 변경이 구조를 정한다
### 직접 만든 예: 카페 메뉴
메뉴마다 클래스를 만들면 시작은 깔끔하다.

```java
abstract class Menu { abstract String name(); abstract int price(); }
class Americano extends Menu { String name() { return "아메리카노"; } int price() { return 4_000; } }
class Latte extends Menu { String name() { return "라떼"; } int price() { return 4_500; } }
```
하지만 계절마다 메뉴가 열 개씩 바뀐다면? 행동은 같고 **값만 다른** 클래스가 쌓이고, 메뉴 하나를 더하려고 배포해야 한다.

값만 다르면 클래스가 아니라 객체로 구분한다. 종류를 뜻하는 객체를 따로 두는 방법이다(Type Object).

```java
record MenuType(String name, int price) {}

class OrderedDrink {
    private final MenuType type;
    private int shots;
    OrderedDrink(MenuType type) { this.type = type; }
    void addShot() { shots++; }
    int price() { return type.price() + shots * 500; }
}
```
이제 메뉴는 데이터라 파일이나 DB에서 읽어 오면 된다.

```json
[
  { "name": "아메리카노", "price": 4000 },
  { "name": "유자차", "price": 5000 }
]
```
| 상황 | 고를 것 |
|---|---|
| 종류마다 **행동**이 다르다 | 클래스로 나눈다 |
| 종류마다 **값**만 다르고 자주 는다 | 종류를 객체로 만든다 |

## 도메인 모델은 출발점
도메인 모델은 현실을 그대로 옮긴 그림이 아니라, 사람들의 생각과 코드 사이의 거리를 줄여 주는 도구다. 처음 그린 모델에 코드를 억지로 맞추지 않는다. 행동과 변경을 고민하다 코드가 달라지면 모델도 고친다. 분석, 설계, 구현이 서로 다른 그림이 아니라 하나로 이어지게 하는 것이 목표다.
