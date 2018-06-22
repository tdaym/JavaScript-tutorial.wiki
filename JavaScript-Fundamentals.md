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
