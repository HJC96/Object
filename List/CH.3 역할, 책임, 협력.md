# CH.3 역할, 책임, 협력

| 말 | 내 말로 |
|---|---|
| 협력 | 한 기능을 위해 객체들이 부탁을 주고받는 것 |
| 책임 | 협력에서 맡은 일. 하는 것과 아는 것이 있다 |
| 역할 | 바꿔 끼울 수 있는 책임 묶음 |

## 책임을 고르는 순서
1. 시스템이 해야 할 일을 메시지 하나로 적는다.
2. 그 일에 필요한 정보를 가장 잘 아는 객체에게 맡긴다.
3. 혼자 못 하는 부분은 새 메시지로 만들어 다른 객체에게 부탁한다.
4. 더 부탁할 것이 없을 때까지 되풀이한다.

## 직접 만든 예: 분실물 찾기
"잃어버린 물건을 찾아 줘"에서 시작한다.

```text
이용자       -- 찾아 줘(특징) -->  분실물센터
분실물센터   -- 맞니?(특징)   -->  보관품      (특징은 보관품이 안다)
분실물센터   -- 꺼내 줘(칸)   -->  보관함      (칸은 보관함이 안다)
```

```java
class FoundItem {
    private final String color;
    private final String kind;

    FoundItem(String color, String kind) { this.color = color; this.kind = kind; }

    boolean matches(String color, String kind) {
        return this.color.equals(color) && this.kind.equals(kind);
    }
}

class LostAndFound {
    private final List<FoundItem> items = new ArrayList<>();

    void keep(FoundItem item) { items.add(item); }

    Optional<FoundItem> find(String color, String kind) {
        return items.stream().filter(item -> item.matches(color, kind)).findFirst();
    }
}
```

## 메시지가 객체를 고른다
- 필요한 메시지부터 정하면 쓸데없는 공개 메서드가 생기지 않는다.
- 부탁하는 쪽의 말로 이름을 짓게 되어 "어떻게"가 새어 나가지 않는다.

## 행동이 상태를 정한다
`FoundItem`에 색과 종류가 있는 것은 `matches`에 답해야 하기 때문이다. 필드부터 정하면 안쪽 모양이 밖으로 드러나기 쉽다.

## 역할
찾은 물건을 알리는 방법이 문자든 앱 알림이든 "알려 주는 것"이면 된다. 이 자리를 역할로 두면 협력은 그대로 두고 맡는 객체만 바꾼다. 연극의 배역과 배우처럼, 한 객체가 여러 역할을 맡을 수도 있다. 맡을 객체가 하나뿐이면 처음부터 역할을 따로 만들지 않아도 된다.
