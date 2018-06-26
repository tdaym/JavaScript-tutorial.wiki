# 変数(Variables)
https://javascript.info/variables

**let** : 変数を宣言
```
let message;
```
**const**：定数（変更されていない）変数を宣言
```
const myBirthday = '18.04.1982';
```
変数の名前にlet, class, return, functionは使えません。

# Data types
https://javascript.info/types

**number**：任意の数値：整数または浮動小数点
```
let n = 123;
```
**string**：任意の文字列。文字列には1つ以上の文字を含めることができます
```
let str = "Hello";
let str2 = 'Hello';
let phrase = `Hello ${str}`;
```
**booleanfor**：true(yes,correct) or false(no,incorrect)
```
let nameFieldChecked = true;
```
**null**：空
```
let age = null;
```
**undefined**：未割り当て値
**object**：より複雑なデータ構造
**symbol**：引数の型を返す

# Comparisons
https://javascript.info/comparison

* `a > b、a < b`：より大きい/より小さい
* `a >= b、a <= b`：大きい/小さいか等しい
* `a == b`：等しい
* `a != b`：等しくない

* `true`：“yes”, “correct” or “truth”
* `false`：“no”, “wrong” or “a lie”
```
alert( 2 > 1 );  // true (correct)
alert( 2 == 1 ); // false (wrong)
alert( 2 != 1 ); // true (correct)
```

# Interaction: alert, prompt, confirm
https://javascript.info/alert-prompt-confirm

### alert
メッセージを表示します。
```
alert("Hello");
```
### prompt
ユーザーにテキストの入力を求めるメッセージが表示されます。
テキストを入力するとその値を返します。
```
let age = prompt('How old are you?', 100);
alert(`You are ${age} years old!`);
```
### confirm
メッセージを表示し、ユーザが「OK」または「CANCEL」が表示されます。
```
let isBoss = confirm("Are you the boss?");
alert( isBoss ); 
```


# Logical operators
https://javascript.info/logical-operators

### || (OR)
```
alert( 1 || 0 ); // 1 (1 is truthy)
alert( true || 'no matter what' ); // (true is truthy)
alert( null || 1 ); // 1 (1 is the first truthy value)
alert( null || 0 || 1 ); // 1 (the first truthy value)
alert( undefined || null || 0 ); // 0 (all falsy, returns the last value)
```

### && (AND)
```
// if the first operand is truthy,
// AND returns the second operand:
alert( 1 && 0 ); // 0
alert( 1 && 5 ); // 5

// if the first operand is falsy,
// AND returns it. The second operand is ignored
alert( null && 5 ); // null
alert( 0 && "no matter what" ); // 0
```

### ! (NOT)
```
alert( !true ); // false
alert( !0 ); // true
```

# Loops: while and for
https://javascript.info/while-for

* `while`：loopの前に条件がチェックされます
* `do..while`：loopの後で条件がチェックされます
* `for (;;)`：loopの前に条件がチェックされ、追加設定が利用可能です
* `continue`：該当する条件だけskipされます
* `break`：loopを終了させます


# switch
https://javascript.info/switch

```
switch(x) {
  case 'value1':  // if (x === 'value1')
    ...
    [break]

  case 'value2':  // if (x === 'value2')
    ...
    [break]

  default:
    ...
    [break]
}
```