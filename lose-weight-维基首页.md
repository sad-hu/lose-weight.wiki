欢迎来到 lose-weight 的 wiki!

## Version 2 API 草案

### 词汇表

- 字段名 -> key, key1, key2, ...
- 新字段名（用于替换旧有字段名） -> nweKey, newKey1, newKey2, ...
- 字段值 -> value, value1, value2, ...
- 新的字段值 -> newValue, newValue1, newValue2, ...
- 字段处理函数 -> handle
- 函数内部过程 -> procedure
- 返回 -> return
- 参数 -> parameters
- this 参数 -> thisArg
- 字段选项 -> option, option1, option2, ...
- 外部工具 -> tool, tool1, tool2, ...



函数 choose 调用形式

``` javascript
choose(
  'key1', 
  ['key2', 'newKey2'], 
  [
    'key3', 
    function(value3) {
      /* 
        procedure; 
        return newValue3
       */
    }
  ],
  [
    'key4', 
    function(value4) {
      /* 
        procedure; 
        return newValue4
       */
    }, 
    'newKey4'
  ]
)
```

函数 from 调用形式

``` javascript
from([
  {key: 'value', key2: 'value2', key3: 'value3'}, 
  {key: 'value4', key2: 'value5', key4: 'value6'}
])

from({
  key: 'value', 
  key2: 'value2', 
  key3: function(parameters) {
    /* procedure */
  }
})
```

辅助函数 assist 调用形式

``` javascript
assist(handle, thisArg, option, option2, tool, tool_2)
```


## 异常与警告

``` javascript
choose(...parameters)
```

### 异常情况：

- parameters 长度为 0
- parameters 中某项类型错误，某项的长度为 0
    - parameters 中某数组类型子项
      - 子项中的第 1 项类型错误或长度为 0
      - 子项中的第 2 项类型错误或长度为 0
      - 子项中的第 3 项类型错误或长度为 0


### 警告情况：

parameters 中某数组类型子项长度大于 3

### 策略

