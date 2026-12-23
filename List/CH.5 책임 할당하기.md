# CH.5 책임 할당하기

## 질문의 순서 바꾸기
"이 클래스가 무엇을 해야 하지?"가 아니라 **"이 메시지를 누구에게 보내지?"** 라고 묻는다.

## GRASP 패턴 정리
책임을 어디에 둘지 고를 때 쓰는 기준들이다.

| 패턴 | 내 말로 |
|---|---|
| Information Expert | 필요한 정보를 아는 객체에게 맡긴다 |
| Low Coupling | 후보가 여럿이면 새 의존성이 덜 생기는 쪽 |
| High Cohesion | 그 객체의 원래 일과 어울리는 쪽 |
| Creator | 포함하거나 재료를 가진 객체가 만든다 |
| Polymorphism | 타입에 따른 `if` 대신 타입마다 클래스를 둔다 |
| Protected Variations | 바뀔 곳 앞에 인터페이스를 세운다 |

## 직접 만든 예: 도서관 대출
"이 책을 빌려 줘"를 누가 받을까.

- 한도는 회원이 안다. `Member`가 `canBorrow`에 답한다.
- 대출 기간은 책 종류마다 다르다. 종류별로 답하게 한다(Polymorphism).
- 대출 기록 `Loan`은 회원과 날짜를 다 가진 `LendingDesk`가 만든다(Creator).

```java
interface LoanTerm { LocalDate dueDate(LocalDate from); }
class NovelTerm implements LoanTerm {
    public LocalDate dueDate(LocalDate from) { return from.plusDays(14); }
}
class MagazineTerm implements LoanTerm {
    public LocalDate dueDate(LocalDate from) { return from.plusDays(3); }
}

record Loan(String memberName, LocalDate due) {}

class Member {
    private final String name;
    private int borrowed;
    Member(String name) { this.name = name; }
    boolean canBorrow() { return borrowed < 5; }
    String borrow() { borrowed++; return name; }
}

class LendingDesk {
    Loan lend(Member member, LoanTerm term, LocalDate today) {
        if (!member.canBorrow()) throw new IllegalStateException("대출 한도 초과");
        return new Loan(member.borrow(), term.dueDate(today));
    }
}
```
만화책 기간이 새로 생겨도 `LendingDesk`는 그대로다.

## 응집도가 낮다는 신호
- 서로 다른 이유로 자주 고친다.
- 객체를 만들 때 어떤 필드는 비워 둔다.
- 메서드들이 쓰는 필드가 두 무리로 나뉜다. 그 경계로 클래스를 나눈다.

## 캡슐화가 변경을 막는 예
입금 수수료가 생겨도 쓰는 쪽은 바뀌지 않는다.

```java
class BankAccount {
    private int balance;
    void deposit(int amount) { balance += (int) (amount * 0.95); } // 나중에 생긴 수수료
    void withdraw(int amount) { balance -= amount; }
    int balance() { return balance; }
}
```

## 처음부터 잘 안 될 때
일단 돌아가는 긴 메서드를 쓰고, 작은 메서드로 나누고, 각 메서드를 **자기가 쓰는 데이터가 있는 클래스**로 옮긴다. 이렇게 고쳐 가도 책임부터 설계한 것과 비슷한 곳에 닿는다.
