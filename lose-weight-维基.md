欢迎来到 lose-weight 的 wiki!

## Version 2 草案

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
- 接口返回数据或本地数据或本地对象（可枚举） -> source
- 接收 source 函数 -> from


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
// 声明
function choose(...parameters) {/* procedure */}
function from(source) {/* procedure */}

// 链式调用
choose(
  'key', 
  ['key2', 'newKey2'], 
  ['key3', handle], 
  ['key4', handle, 'newKey4']
).from(source)
```

### 异常情况

#### parameters

- parameters 长度为 0
  - parameters 中子项类型错误或长度为 0
  - 数组子项的长度小于 2 或大于 3
    - 子项中第一项类型错误或长度为 0
    - 子项中第二项类型错误
    - 如果子项中第二项类型是 String
      - 子项中第三项不能存在
    - 如果子项中第二项类型是 Function
      - 子项中第三项类型错误或长度为 0

#### source

- source 不是数组类型或对象类型；如果是数组类型，其长度为 0，如果是对象类型，其可枚举属性个数为 0

### 警告情况

- source 类型为数组时，其某项类型如果不是对象或者是对象但其可枚举属性个数为 0，则将发出警告，并忽略该项