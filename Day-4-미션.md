# Day 4 미션
## 1. 읽기 좋은 코드로 리팩토링 해보기
### 미션 주제
<p>✔️ 사용자가 생성한 '주문'이 유효한지를 검증하는 메서드. </p>
<p>✔️ Order는 주문 객체이고, 필요하다면 Order에 추가적인 메서드를 만들어도 된다. (Order 내부의 구현을 구체적으로 할 필요는 없다.) </p>
<p>✔️ 필요하다면 메서드를 추출할 수 있다.</p>

```java
public boolean validateOrder(Order order) {
    if (order.getItems().size() == 0) {
        log.info("주문 항목이 없습니다.");
        return false;
    } else {
        if (order.getTotalPrice() > 0) {
            if (!order.hasCustomerInfo()) {
                log.info("사용자 정보가 없습니다.");
                return false;
            } else {
                return true;
            }
        } else if (!(order.getTotalPrice() > 0)) {
            log.info("올바르지 않은 총 가격입니다.");
            return false;
        }
    }
    return true;
}
```

### 미션 수행
1. early return 으로 인해 필요없는 else와 중첩if문 제거
2. if 조건문에서 !은 가독성이 떨어지므로 사용하지 않는다.
3. 추상화의 depth 맞추기(showLogInfo 함수를 만들어 구체적인 구현코드를 validateOrder 함수에서 제거)

```java
public boolean validateOrder(Order order) {
   if (order.empty()) {
       showLogInfo("주문 항목이 없습니다.");
       return false;
   }
   if (order.getTotalPrice() < 0) {
       showLogInfo("올바르지 않은 총 가격입니다.");
       return false;
   }
   if (order.hasNotCustomerInfo()) {
       showLogInfo("사용자 정보가 없습니다.");
       return false;
   }
   return true;
}
    
private void showLogInfo(String message){
    log.info(message);
}
```

## 2. 자신의 언어로 SOLID 정리하기
👍 SRP(Single Responsibility Principle) : 하나의 클래스는 단 하나의 책임만을 가져야 한다.
👍 OCP(Open-Closed Principle) : 확장에는 열려있고 수정에는 닫혀있어야 한다.
👍 LSP(Liskov Substitution Principle) : 부모 클래스를 자식 클래스로 바꿀 수 있어야 한다.
👍 ISP(Interface Segregation Principle) : 필요한 인터페이스만 제공해야 한다.
👍 DIP(Dependency Inversion Principle) : 구현 클래스말고 인터페이스에 의존해야 한다.