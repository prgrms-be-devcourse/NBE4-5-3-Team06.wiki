## ☑️ 코드 컨벤션

### 주석 작성 규칙

⭐️ **주석은 설명하려는 구문에 맞춰 들여쓰기 합니다.**

```jsx
// Good
function someFunction() {
  ...

  // statement에 관한 주석
  statements
}
```

***

⭐️ **주석은 메서드의 기능 설명 주석과 추가 설명의 주석으로 이루어집니다.**

``` java
// 자신의 장바구니에 상품 추가
	@PostMapping
	public RsData<Void> addCartItemToCart(@RequestBody @Valid AddItemReqBody addItemReqBody,
		@Login CustomUserDetails userDetails) {
		User actor = User.builder()
			.id(userDetails.getUserId())
			.email(userDetails.getEmail())   // 부가 설명 주석
			.build(); 
			/*
			자세한 설명
			*/

		Cart cart = cartService.getMyCart(actor);
		cartItemService.addCartItem(cart, addItemReqBody.id(), addItemReqBody.quantity());

		return new RsData<>(
			"200-1",
			"장바구니에 상품이 추가되었습니다."
		);
	}
```


***

⭐️ **문자열 처리 규칙**

문자열을 처리할 때는 쌍따옴표를 사용하도록 합니다.
``` java
//좋은 예
String greeting = "Hello, World!";
System.out.println(greeting);

// 나쁜 예
String greeting = 'Hello, World!';  // 잘못된 따옴표 사용
System.out.println(greeting);
```
***

⭐️ **세미콜론 사용**

문장이 종료될 때는 세미콜론을 붙여줍니다.

```java
// 좋은 예
int x = 10;
int y = 20;
int sum = x + y;
System.out.println(sum);

// 나쁜 예
int x = 10
int y = 20
int sum = x + y
System.out.println(sum)  // 세미콜론 누락
   ```

***

🐫 **함수명 및 변수명 작성 규칙**

함수명, 변수명은 카멜케이스로 작성합니다.

``` java
// 좋은 예
int totalAmount = 100;
public void calculateTotal(int amount) {
    totalAmount = amount;
}

// 나쁜 예
int TotalAmount = 100;  // 첫 글자가 대문자
public void CalculateTotal(int amount) {  // 첫 글자가 대문자
    TotalAmount = amount;
}

// UUID와 같은 축약어는 전체 다 대문자로 작성합니다.
String userUUID = "123e4567-e89b-12d3-a456-426614174000";

```
***



☝ **코드 가독성 규칙**

가독성을 위해 한 줄에 하나의 문장만 작성합니다.

```java
// 좋은 예
public class Calculator {
    public static void main(String[] args) {
        int x = 10;
        int y = 20;
        int z = x + y;

        System.out.println(z);
    }
}

// 나쁜 예
public class Calculator {
    public static void main(String[] args) {
        int x = 10; int y = 20; int z = x + y; System.out.println(z); // 한 줄에 여러 문장 작성
    }
}
   ```


***


☝ **연산자 및 콤마 공백 규칙**

연산자 사이에는 공백을 추가하여 가독성을 높입니다.

``` jsx
a+b+c+d // bad
a + b + c + d // good
   ```

콤마 다음에 값이 올 경우 공백을 추가하여 가독성을 높입니다.
``` jsx
var arr = [1,2,3,4]; //bad
var arr = [1, 2, 3, 4]; //good
   ```

***

🔠 **생성자 함수명 규칙**

생성자 함수명의 맨 앞글자는 대문자로 합니다.

``` jsx
function Person(){}
   ```


***

☑️ **코드 컨벤션이 필요한 이유**

팀원끼리 코드를 공유하기 때문에 일관성있는 코드를 작성하면 서로 이해하기 쉽습니다.

나중에 입사 지원 시 프로젝트를 하며 코드 컨벤션을 만들어 진행했다고 하면 협업 면에서 유리하게 작용할 수 있습니다.