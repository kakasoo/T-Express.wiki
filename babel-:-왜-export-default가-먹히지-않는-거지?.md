```jsx
// .babelrc
{
    "presets": ["@babel/env"],
    "plugins": ["transform-es2015-modules-commonjs"]
}
```

바벨은 할 때마다 참 헷갈리는 것 같다.

plugins가 어떻게 변환할 것인가를 의미하는데, 이 상태로 사용했을 때 문제가 있었다.

```bash
// from
export default moduleName;

// to
export["default"] = moduleName;
```

위에서 아래와 같은 방식으로 변환이 이루어지고,

```bash
import moduleName from 'moduleName';

moduleName // X
moduleName.default // O
```

사용을 할 때 moduleName을 import하면 끝나는 게 아니라, moduleName의 default를 써야 했다.

이건 내가 의도한 게 아니었고, 고치기 위해서 이것저것 건드려봤는데, 코드의 문제가 아니었다.

내가 export를 어떻게 하든 간에 변환은 저런 식이었고, default로 내보낼 수가 없었다.

```bash
{
    "presets": ["@babel/env"],
    "plugins": ["transform-es2015-modules-commonjs", "add-module-exports"]
}
```

[babel-plugin-add-module-exports](https://www.npmjs.com/package/babel-plugin-add-module-exports)

그래서 add-moudle-exports 플러그인을 추가함으로써 해결하였다.

이후 다시 확인을 해보면, 아래 형식으로 변환이 되었고 default를 쓸 수 있음을 확인했다.

```bash
exports["default"] = moduleName;
module.exports = exports.default;
```