欢迎来到 lose-weight 的 wiki!

## Version 2 API 草案

函数 choose 调用形式

``` javascript
choose(
  'key1', 
  ['key2', 'replaceKey2'], 
  [
    'key3', 
    function(value3) {
      /* procedure for value 3; return newValue */
    }
  ],
  [
    'key4', 
    function(value4) {
      /* procedure for value 4; return newValue */
    }, 
    'replaceKey4'
  ]
)
```

函数 from 调用形式

``` javascript
from([
  {a: 'a', b: 'b', c: 'c'}, 
  {a: 'aa', b: 'bb', d: 'd'}
])

from({
  a: 'a', 
  b: 'b', 
  c: function(parameters) {
    /* procedure */
  }
})
```

辅助函数 assist 调用形式

``` javascript
// 待定
```
