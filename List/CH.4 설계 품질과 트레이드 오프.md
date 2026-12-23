# CH.4 설계 품질과 트레이드 오프

데이터를 먼저 정하고 설계하면 어떤 문제가 생기는지에 대한 정리다.

## 두 가지 출발점
| 데이터부터 | 책임부터 |
|---|---|
| 이 객체에 무엇을 저장할까 | 이 객체에게 무엇을 부탁할까 |
| 객체를 따로 떼어 놓고 본다 | 협력 안에서 본다 |
| get, set이 늘어난다 | 동작 이름이 늘어난다 |

## 직접 만든 예: 주차권
```java
// 데이터부터 만든 주차권: 판단은 모두 밖에서 한다
class ParkingTicket {
    private String type;          // "HOUR" 또는 "DAY"
    private int hours;            // HOUR일 때만 쓴다
    private LocalDate validDay;   // DAY일 때만 쓴다
    // get, set ...
}

class Gate {
    boolean open(ParkingTicket t, int usedHours, LocalDate today) {
        if (t.getType().equals("HOUR")) return usedHours <= t.getHours();
        return t.getValidDay().equals(today);
    }
}
```
냄새가 나는 부분:
- `type`에 따라 쓰는 필드가 다르다.
- 필드 하나마다 get, set이 있어 안쪽 모양이 다 보인다.
- 월 주차권이 생기면 `ParkingTicket`, `Gate`, 화면까지 함께 고친다.

```java
// 책임부터: "지금 나가도 되니?"라고 묻는다
interface ParkingTicket { boolean allowsExit(int usedHours, LocalDate today); }

record HourTicket(int hours) implements ParkingTicket {
    public boolean allowsExit(int usedHours, LocalDate today) { return usedHours <= hours; }
}

record DayTicket(LocalDate day) implements ParkingTicket {
    public boolean allowsExit(int usedHours, LocalDate today) { return day.equals(today); }
}
```

## 품질을 보는 세 가지
| 기준 | 스스로 묻기 |
|---|---|
| 캡슐화 | 필드 타입을 바꾸면 밖의 코드도 바뀌나? |
| 응집도 | 이 클래스를 고칠 이유가 몇 가지인가? |
| 결합도 | 이 변경 하나로 몇 개 파일을 여나? |

캡슐화가 되면 나머지 둘도 따라 좋아지므로 먼저 본다. `private` 필드라도 get, set을 전부 열면 캡슐화가 아니다. 매개변수 목록으로 필드가 드러나는 것도 마찬가지다.
