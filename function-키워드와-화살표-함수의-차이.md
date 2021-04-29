```jsx
function say () {
	console.log('say');
}
console.log(say.prototype.constructor === say); // true
```

아무래도 function ( 어쩌면 객체 )의 기본 생성자는 자기 자신인 모양이다.

```jsx
console.log(Number.prototype.constructor === Number); // true
```

이는 다른 wrapper 함수를 통해서도 확인할 수 있다.

그렇지만 화살표 함수를 사용할 때에는 이 방식이 통하지 않는 것을 알 수 있다.

```jsx
const say = () => console.log('say');
console.log(say.prototype); // undefined
```

애초에 화살표 함수로 만들었을 때에는 동일한 동작을 하는 함수라고 하더라도 프로토타입이 없다.

이는 화살표 함수 내부에서 this를 사용하지 않았기 때문이 아니다.

일단 이 경우에는 두 가지 부분에 대해서 생각해볼 수 있다.

첫째, 그저 화살표 함수는 선언된 함수의 바깥 중 가장 가까운 객체를 this로 가리키게 되기 때문이다.

이 부분은 이해하기 쉬운 부분이다.

오히려 그냥 화살표 함수가 이해하기가 더 쉬운 부분이 있다.

```jsx
const say = () => {
    this.name = "kakasoo";
    console.log(this.name);
};
say(); // kakasoo
console.log(this); // { name : kakasoo }
console.log(say.prototype); // undefined
```

그렇지만, 둘째, 메서드로 호출된 화살표 함수는 독립적으로 동작한다는 부분은 헷갈릴 수 있다.

함수를 수정하고, 아래와 같이 outer 라는 객체를 주도록 해보자.

```jsx
const outer = {
    say1: function () {
        console.log(this);
    },

    say2: () => {
        console.log(this);
    },
};

outer.say1(); // { say1 : [Function: say1], say2 : [Function: say2] }
outer.say2(); // {}
```

둘 모두 this를 출력하게 하였음에도 불구하고, 위의 경우에는 outer 객체가 출력되었고,

아래의 경우에는 빈 객체가 출력되었다.

아래의 함수는 사실 상 outerSay() 라는 이름의 함수처럼, outer랑 무관한, 독립적인 함수인 셈이다.

빈 객체처럼 보이는 저 this가 사실 global의 this이다.

결론적으로 말하면, 프로토타입의 생성 유무가 function과 화살표 함수의 차이라고 할 수 있겠다.