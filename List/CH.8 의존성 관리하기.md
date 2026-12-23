# CH.8 의존성 관리하기

## 의존성이란
A가 일하려면 B가 있어야 하거나, B가 바뀌면 A도 바뀔 수 있으면 A는 B에 의존한다. B가 의존하는 C까지 영향이 올 수도 있지만(전이), B가 잘 감추면 거기서 멈춘다.

## 코드의 의존성과 실행할 때의 의존성
```java
interface Storage { void save(String name, String text); }

class DiskStorage implements Storage {
    public void save(String name, String text) { System.out.println("디스크: " + name); }
}
class CloudStorage implements Storage {
    public void save(String name, String text) { System.out.println("클라우드: " + name); }
}

class Diary {
    private final Storage storage;
    Diary(Storage storage) { this.storage = storage; }
    void write(String text) { storage.save("오늘 일기", text); }
}
```
`Diary` 코드는 `Storage`만 안다. 실행할 때 디스크나 클라우드와 연결된다. 자기가 어디서 쓰일지 모를수록(컨텍스트 독립성) 여러 곳에서 다시 쓸 수 있다.

## 의존성을 연결하는 방법
| 방법 | 어울리는 때 |
|---|---|
| 생성자 | 항상 필요한 것. 기본으로 쓴다 |
| setter | 쓰는 도중 바꿔야 하는 것. 빠뜨리면 null이다 |
| 메서드 인자 | 그 순간에만 필요한 것 |

## 결합도는 "얼마나 아는가"
구체 클래스, 추상 클래스, 인터페이스 순으로 알아야 할 것이 줄어 느슨해진다. 의존성이 있다는 것 자체는 나쁘지 않다. 특정 상황에 묶이는 것이 나쁘다.

## 드러내기
생성자에 보이면 명시적인 의존성, 안에서 몰래 만들면 숨은 의존성이다. 숨기면 쓰는 사람이 코드를 열어 봐야 알 수 있다.

```java
class Diary {
    private final Storage storage = new DiskStorage(); // 밖에서는 모르고, 바꿀 수도 없다
}
```
`new`가 문제인 이유는 구체 클래스 이름과 그 생성자 인자까지 알게 되기 때문이다. 만드는 일은 밖으로 옮기고 안에서는 쓰기만 한다.

그래도 괜찮은 경우:
- 대부분 같은 것을 쓰면 기본값을 만드는 생성자를 하나 더 둔다.
- `ArrayList`처럼 바뀔 일이 거의 없는 표준 클래스는 직접 만들어도 된다.

## 조합으로 늘리기
`Diary`를 고치지 않고 새로운 동작을 만들 수 있다.

```java
class NoStorage implements Storage {
    public void save(String name, String text) { }
}

class MultiStorage implements Storage {
    private final List<Storage> targets;
    MultiStorage(List<Storage> targets) { this.targets = targets; }
    public void save(String name, String text) {
        for (Storage target : targets) target.save(name, text);
    }
}
```
"저장 안 함"과 "여러 곳에 저장"이 예외 처리가 아니라 또 하나의 저장소가 된다.
