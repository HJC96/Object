# CH.15 디자인 패턴과 프레임워크

| | 다시 쓰는 것 | 형태 |
|---|---|---|
| 디자인 패턴 | 설계 아이디어 | 역할, 책임, 협력의 본보기. 코드는 내가 쓴다 |
| 프레임워크 | 설계와 코드 | 뼈대가 이미 있고 빈칸을 채운다 |

## 패턴
자주 나오는 문제와, 실제로 써 보고 통했던 해법의 짝이다. 이름이 있어 대화가 짧아진다.

| 크기 | 하는 일 |
|---|---|
| 아키텍처 패턴 | 시스템 전체 구조 |
| 디자인 패턴 | 몇몇 객체의 협력 |
| 이디엄 | 특정 언어에서 쓰는 요령 |
| 분석 패턴 | 업무 개념을 모델링하는 방법 |

### 패턴은 클래스가 아니라 역할이다
Composite 패턴의 등장 역할은 클래스 이름이 아니다. 한 클래스가 여러 역할을 해도 되고, 여러 클래스가 한 역할을 나눠도 된다.

```java
interface Task { int minutes(); }

record SingleTask(int minutes) implements Task {}

record TaskGroup(List<Task> tasks) implements Task {
    public int minutes() { return tasks.stream().mapToInt(Task::minutes).sum(); }
}
```
```java
Task cleaning = new TaskGroup(List.of(new SingleTask(10), new SingleTask(20)));
Task today = new TaskGroup(List.of(cleaning, new SingleTask(15)));
today.minutes(); // 45
```
쓰는 쪽은 하나인지 묶음인지 구분하지 않는다.

### 패턴마다 감추는 변경이 다르다
| 패턴 | 감추는 것 | 방법 |
|---|---|---|
| Strategy | 알고리즘 | 합성 |
| Template Method | 알고리즘의 한 단계 | 상속 |
| Composite | 하나인지 여럿인지 | 합성 |
| Decorator | 덧붙인 기능의 수와 순서 | 합성 |
| Factory Method | 만드는 클래스 | 상속 |

구조가 비슷해도 의도가 다르면 다른 패턴이다. 패턴을 쓰고 싶어서 쓰면 필요 없는 복잡함만 남는다. 감출 변경이 있는지 먼저 본다.

## 프레임워크
### 의존성 역전
바뀌기 쉬운 세부 코드가 잘 안 바뀌는 정책에 기대게 하면, 정책 쪽만 떼어 여러 곳에서 다시 쓸 수 있다. 그 정책과 협력 흐름을 코드로 굳혀 둔 것이 프레임워크다.

### 제어의 역전
라이브러리는 내가 부르고, 프레임워크는 나를 부른다.

```java
abstract class BatchJob {
    // 흐름은 뼈대가 정한다
    final void run() {
        System.out.println("시작");
        for (String item : read()) process(item);
        System.out.println("끝");
    }
    protected abstract List<String> read();
    protected abstract void process(String item);
}

// 내가 채우는 빈칸
class BirthdayMail extends BatchJob {
    protected List<String> read() { return List.of("하늘", "바다"); }
    protected void process(String name) { System.out.println(name + "에게 축하 메일"); }
}
```
언제 불릴지는 내가 정하지 않는다. 처음 스프링을 쓸 때 "이 메서드는 누가 부르지?"가 헷갈렸다면 이 때문이다.
