ES5에서는 class 키워드가 없었다.

따라서 ES5는 class 키워드 없이, function를 이용해서 클래스를 구현해야 했다.

new operator(연산자)는 아무래도 이런 필요성에서 나온 게 아닌가 싶다. ( new는 연산자다. )

new 연산자는 사용자 정의 객체 타입 또는 내장 객체 타입의 인스턴스를 생성한다.

```jsx
function Person(color) {
    this.race = color;
    this.getRace = function () {
        console.log(this.race);
    };
}

function Student(color, name) {
    Person.call(this, color);
    this.name = name || "kakasoo";
}
```

new 라는 키워드를 뭐라고 이해하면 좋을까?

나는 일단 new 라는 키워드를, function을 함수로서 사용하지 않는 것이라고 이해하고 있다.

위 코드에 이어서 아래와 같은, 두 줄의 코드가 있다고 해보자.

```jsx
const student1 = Student("yellow", "kakasoo");
const student2 = new Student("yellow", "kakasoo");
```

student1의 경우에는 console.log를 찍어보면 undefined가 나온다.

당연한 소리인 게, Student라는 함수는 아무런 반환형이 없기 때문이다.

하지만 student2의 경우에는 console.log를 찍으면 객체가 나온다.

차이를 더 비교하기 위해서 이번에는 Student에 return 값을 넣어보자.

```jsx
function Person(color) {
    this.race = color;
    this.getRace = function () {
        console.log(this.race);
    };
}

function Student(color, name) {
    Person.call(this, color);
    this.name = name || "kakasoo";
    return 987654321;
}

const student1 = Student("yellow", "kakasoo");
console.log(student1); // 987654321

const student2 = new Student("yellow", "kakasoo");
console.log(student2); // Student { race:'yellow', getRace:[Function(anonymous)], name:'kakasoo' }
```

함수처럼 반환형을 넣어본 결과  student1은 이전과 같이 undefined가 아니라 987654321이 나온다.

반면 student2에서는 987654321과 관련된 것을 찾아볼 수 없다.

```jsx
console.log(student2 instanceof Student); // true
```

student2에는 반환형과 상관없이, 어떠한 객체가 만들어져 있는데, 이는 Student의 instance이다.

앞서 new 연산자의 정의와 일맥상통한다.

---
### 21-05-02
새로 발견한 사실인데, prototype으로 상속한 경우에는 말 그대로 상속만이 이루어지지만,  
new를 사용한 경우에는 실제 생성까지 이루어진다.  
http.ServerResponse ( http 모듈 )을 상속받아 custom Response를 만드려고 하는 경우 실질적으로 생성하는 것은 사용자의 요청이 있을 경우이기 때문에, 생성을 미리 해서는 안 된다.  
따라서 prototype을 사용하는 것이 더 적합해보인다. :)