# CH.13 서브클래싱과 서브타이핑

## 타입
| 관점 | 타입이란 |
|---|---|
| 개념 | 공통점으로 묶은 것. 이름(심볼), 정의(내연), 속하는 것들(외연)이 있다 |
| 언어 | 할 수 있는 연산을 정하고 그 뜻을 알려 주는 것 |
| 객체지향 | **퍼블릭 인터페이스가 같은 객체들의 묶음** |

객체지향에서는 안의 데이터가 달라도 같은 메시지에 답하면 같은 타입이다. 데이터가 같아도 답하는 메시지가 다르면 다른 타입이다.

```java
// '언어'라는 타입: 이름은 Language, 정의는 아래 메서드, 속하는 것은 구현한 객체들
interface Language { String run(String code); }

class JavaLanguage implements Language {
    public String run(String code) { return "JVM에서 실행: " + code; }
}
class JavaScriptLanguage implements Language {
    public String run(String code) { return "자바스크립트 엔진에서 실행: " + code; }
}
```
더 넓은 쪽이 슈퍼타입, 더 좁고 특별한 쪽이 서브타입이다.

## 상속해도 되는지 묻는 두 가지
1. "~은 ~이다"라고 말할 수 있는가?
2. **쓰는 쪽에서 둘을 똑같이 다뤄도 되는가?** 이쪽이 더 중요하다.

## 직접 만든 예: 화분
```java
class Plant {
    protected int water;
    void water(int ml) { water += ml; }
    int waterLevel() { return water; }
}

// 조화도 "식물 모양"이지만 물을 받지 않는다
class PlasticPlant extends Plant {
    @Override void water(int ml) { throw new UnsupportedOperationException(); }
}

class Gardener {
    void care(List<Plant> plants) { for (Plant plant : plants) plant.water(100); }
}
```
`Gardener`는 모든 `Plant`에 물을 줄 수 있다고 믿는데 조화에서 멈춘다. 빈 메서드로 두거나 `instanceof`로 거르는 것도, 결국 쓰는 쪽의 기대를 깨거나 종류를 알게 만드는 것이라 해결이 아니다.

쓰는 쪽의 기대에 맞춰 나누면 된다.

```java
interface Decoration { String look(); }
interface Waterable { void water(int ml); }

class Basil implements Decoration, Waterable {
    private int water;
    public String look() { return "바질"; }
    public void water(int ml) { water += ml; }
}

class PlasticFlower implements Decoration {
    public String look() { return "조화"; }
}
```
쓰는 쪽마다 필요한 만큼만 인터페이스를 나누는 것이 인터페이스 분리 원칙(ISP)이다.

## 서브클래싱과 서브타이핑
| | 목적 | 부모 자리에 자식을 넣어도 되나 |
|---|---|---|
| 서브클래싱(구현 상속) | 코드 재사용 | 보장 못 한다 |
| 서브타이핑(인터페이스 상속) | 타입 계층 | 된다 |

## 리스코프 치환 원칙(LSP)
부모를 쓰는 코드에 자식을 넣어도 **기대한 대로** 돌아가야 한다. 컴파일이 되는 것만으로는 부족하다.

- 맞는지는 클래스만 봐서는 모른다. 쓰는 쪽이 무엇을 기대하는지 봐야 한다.
- 이것이 지켜져야 새 타입을 더해도 기존 코드가 안전하다(OCP).

## 계약으로 말하면
| 조건 | 서브타입이 지킬 것 |
|---|---|
| 사전조건 (부르기 전) | 더 까다롭게 하면 안 된다 |
| 사후조건 (끝난 뒤) | 더 느슨하게 하면 안 된다 |

"100ml를 주면 물 높이가 100 늘어난다"고 약속했다면, "200ml 이상만 받는" 화분도, "가끔 안 늘어나는" 화분도 서브타입이 아니다. 자세한 규칙은 부록 A에 있다.
