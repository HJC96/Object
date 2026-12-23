# CH.7 객체 분해

큰 문제를 나누는 방법이 어떻게 바뀌어 왔는지 정리했다.

| 방법 | 무엇을 기준으로 나누나 | 약한 곳 |
|---|---|---|
| 기능 분해(하향식) | 할 일의 순서 | 할 일이 바뀌면 맨 위부터 바뀐다 |
| 모듈 | 숨기고 싶은 결정 | 여러 개를 만들 수 없다 |
| 추상 데이터 타입 | 데이터와 그 연산 | 새 종류가 생기면 연산마다 고친다 |
| 클래스 | 종류별 객체 | 새 연산이 생기면 종류마다 고친다 |

## 직접 만든 예: 동아리 회비

### 1. 기능부터 나누기
```java
static final Map<String, Integer> PAID = Map.of("가람", 20_000, "나래", 15_000);

public static void main(String[] args) {
    int sum = 0;
    for (int fee : PAID.values()) sum += fee;
    System.out.println("걷은 회비 " + sum);
}
```
"한 사람 것도 보여 줘", "명예 회원은 빼 줘"가 들어오면 `main`부터 흔들린다. 데이터가 어디서 쓰이는지 전부 찾아야 하는 것도 문제다.

### 2. 모듈로 숨기기
데이터를 비공개로 두고 함수로만 다루게 하면, 저장 방법을 바꿔도 밖은 모른다. 다만 회비 장부가 하나뿐이라 동아리가 둘이면 쓸 수 없다.

### 3. 추상 데이터 타입
```java
class Member {
    private final boolean honorary;
    private final int months;
    Member(boolean honorary, int months) { this.honorary = honorary; this.months = months; }

    int fee() { return honorary ? 0 : months * 5_000; }
    String label() { return honorary ? "명예" : "일반"; }
}
```
여러 개를 만들 수 있다. 하지만 종류가 하나 늘면 `fee`, `label`을 모두 고친다.

### 4. 클래스
```java
interface Member { int fee(); String label(); }

record Regular(int months) implements Member {
    public int fee() { return months * 5_000; }
    public String label() { return "일반"; }
}

record Honorary() implements Member {
    public int fee() { return 0; }
    public String label() { return "명예"; }
}
```
`Student`가 늘어도 있던 코드를 고치지 않는다.

## 언제 무엇을
- **종류**가 자주 늘면 클래스로 나눈다.
- **연산**이 자주 늘면 추상 데이터 타입이 낫다.
- 하향식은 이미 풀린 문제를 설명하거나 작은 프로그램을 짤 때 좋다.

클래스 문법을 썼다고 객체지향인 것은 아니다. 안에서 타입을 물어 분기하면 추상 데이터 타입에 가깝다.
