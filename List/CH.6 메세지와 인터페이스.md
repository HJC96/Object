# CH.6 메세지와 인터페이스

## 용어
| 말 | 내 말로 |
|---|---|
| 메시지 | 부탁의 내용. 이름과 인자 |
| 메시지 전송 | 받는 객체까지 정해서 보내는 것 |
| 오퍼레이션 | 인터페이스에 적힌 "할 수 있는 일" |
| 메서드 | 실제로 실행되는 코드 |
| 시그니처 | 이름 + 매개변수 목록 |

```java
interface Greeter {
    void greet(String name);              // 오퍼레이션
}

class KoreanGreeter implements Greeter {
    public void greet(String name) {      // 메서드
        System.out.println("안녕하세요, " + name + "님!");
    }
}

class EnglishGreeter implements Greeter {
    public void greet(String name) {
        System.out.println("Hello, " + name + "!");
    }
}
```

## 좋은 인터페이스를 위한 네 가지

### 1. 디미터 법칙
가까운 객체에게만 말을 건다. 나 자신, 내 필드, 받은 인자, 내가 만든 객체 정도다. 점의 개수가 기준은 아니다. `list.stream().filter(...).toList()`처럼 같은 종류를 계속 다루는 것은 내부를 파고드는 것이 아니다.

### 2. 묻지 말고 시키기
```java
// 전: 상태를 물어보고 밖에서 결정한다
if (door.isLocked()) { door.setLocked(false); door.setOpened(true); }

// 후
door.openWith(key);
```

### 3. 의도를 드러내는 이름
방법이 아니라 목적을 이름에 쓴다. `sortByQuickSort()`보다 `sortByPrice()`, `checkCard()`와 `checkFace()`보다 `verify()`가 바꿔 끼우기 쉽다.

### 4. 명령과 쿼리 나누기
- 명령: 상태를 바꾼다. 값을 돌려주지 않는다.
- 쿼리: 값을 돌려준다. 상태를 바꾸지 않는다.

```java
class WateringPlan {
    private LocalDate next = LocalDate.of(2025, 3, 1);

    // 확인만 하는 줄 알았는데 날짜가 바뀐다. 두 번 부르면 답이 달라진다
    boolean isTodayAndMove(LocalDate today) {
        boolean result = next.equals(today);
        if (result) next = next.plusDays(3);
        return result;
    }

    // 나눈 뒤: 쿼리는 몇 번을 불러도 같다
    boolean isDue(LocalDate today) { return next.equals(today); }
    void moveToNext() { next = next.plusDays(3); }
}
```
같은 입력에 같은 답이 나오면 값으로 바꿔 생각할 수 있어(참조 투명성) 디버깅이 쉽다.

## 원칙은 상황을 이기지 못한다
묻지 말고 시키라고 해서 모든 일을 한 객체에 밀어 넣으면 응집도가 떨어진다. 예를 들어 `Door`에게 출입 기록 화면까지 그리게 할 필요는 없다. 자료 구조는 물어봐도 된다.
