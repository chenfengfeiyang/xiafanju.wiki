### 1、引用

**1.1 对所有的引用使用const，避免使用var。**

这样能确保你不能对引用重新赋值，不会因此出现 bug 或难以理解的代码

`// bad`

`var a = 1;`

`var b = 2;`

`// good`

`const a = 1;`

`const b = 2;`


**1.2 如果你必须对引用赋值，可以使用let代替var。**

因为let是块级作用域，而var是函数作用域

`// bad`

`var count = 1;`

`if (true) {`

  `count += 1;`

`}`

`// good, use the let.`

`let count = 1;`

`if (true) {`

  `count += 1;`

`}`

### 2、对象
**2.1 使用对象字面量创建对象.**

`// bad`

`const item = new Object();`

`// good`

`const item = {};`

**2.2使用对象方法的简写.**

`// bad`

`const atom = {`

    `value: 1,`

    `addValue: function (value) {`

      `return atom.value + value;`

    `},`

`};`

`// good`

`const atom = {`
    `value: 1,`

    `addValue(value) {`

      `return atom.value + value;`

    `},`

`};`

### 3、数组

**3.1使用字面量创建数组 **

`// bad`

`const items = new Array();`

`// good`

`const items = [];`

**3.2添加数组元素的时候使用push代替直接赋值**

`const someStack = [];`

`// bad`

`someStack[someStack.length] = 'abracadabra';`

`// good`

`someStack.push('abracadabra');`


4、字符串
4.1 字符串使用单引号
// bad
const name = "Capt. Janeway";

// good
const name = 'Capt. Janeway';

4.2永远不要对字符串使用eval(),他产生无数的漏洞。

4.3使用模板字符串代替字符串连接

`// bad`
`function sayHi(name) {`
  `return 'How are you, ' + name + '?';`
`}`
`// good`
`function sayHi(name) {`
  `return `How are you, ${name}?`;`
`}`

5、函数
5.1不要在一个非函数代码块中声明一个函数（if,while等等），把这个函数赋值给一个变量代替. 浏览器允许你这么做，但是他们的解析各不相同。

`// 千万不要这样做！`
  `// 有的浏览器会把foo声明为返回first的那个函数`
  `// 而有的浏览器则会让foo返回second`
  `if (true) {`
    `function foo() {`
      `return 'first';`
    `}`
  `}`
  `else {`
    `function foo() {`
      `return 'second';`
    `}`
  `}`
  `foo();`
  `// 记住，这种情况下要使用函数表达式：`
  `let foo;`
  `if (true) {`
    `foo = function() {`
      `return 'first';`
    `};`
  `}`
  `else {`
    `foo = function() {`
      `return 'second';`
    `};`
  `}`
  `foo();`

5.2永远不要命名一个参数为 arguments。这将会覆盖原来函数作用域内的 arguments 对象。

`// bad`
`function foo(name, options, arguments) {`
  `// ...`
`}`

`// good`
`function foo(name, options, args) {`
  `// ...`
`}`

5.3始终将默认参数放到最后

`// bad`
`function handleThings(opts = {}, name) {`
  `// ...`
`}`

`// good`
`function handleThings(name, opts = {}) {`
  `// ...`
`}`

5.4不要重新赋值参数
`// bad`
`function f1(a) {`
  `a = 1;`
  `// ...`
`}`

`function f2(a) {`
  `if (!a) { a = 1; }`
  `// ...`
`}`

`// good`
`function f3(a) {`
  `const b = a || 1;`
  `// ...`
`}`

`function f4(a = 1) {`
  `// ...`
`}`

5.5当您必须使用匿名函数（如在传递一个内联回调时），请使用箭头函数表示法。 

`// bad`
`[1, 2, 3].map(function (x) {`
    `const y = x + 1;`
    `return x * y;`
`});`
 
`// good`
`[1, 2, 3].map((x) => {`
    `const y = x + 1;`
    `return x * y;`
`});`

6、变量
6.1总是使用 const 或 let 来声明变量。
`// bad`
 `superPower =  new  SuperPower();`

 `// good`
 `const superPower =  new  SuperPower();`

6.2使用 const 或 let声明每个变量
` // bad`
 `const items = getItems(),`
`goSportsTeam =  true,`
 `dragonball =  'z';`
 `// good`
 `const items = getItems();`
 `const goSportsTeam =  true;`
 `const dragonball =  'z';`

6.3将所有的 const 和 let 分组
`// bad`
 `let i;`
`const items = getItems();`
`let dragonball;`
 `const goSportsTeam =  true;`
  `let len;`

 `// good`
`const goSportsTeam =  true;`
 `const items = getItems();`
 `let dragonball;`
 `let i;`
 `let length;`

6.4变量不要链式赋值
`// bad`
`let a = b = c =  1;`
`// good`
`let a =  1;`
`let b = a;`
`let c = a;`

7、运算符和比较
7.1使用 === 和 !== 优先于 == 和 !=

7.2诸如 if 语句之类的条件语句使用 ToBoolean 抽象方法来强制求值它们的表达式，并始终遵循以下简单规则：

Objects 求值为 true
Undefined 求值为 false
Null 求值为 false
Booleans 求值为 布尔值
Numbers 如果是 +0、-0、或 NaN 求值为 false ， 否则为 true
Strings 如果是空字符串 '' 求值为 false ， 否则为 true

7.3对于布尔值使用简写，但对于字符串和数字使用显式比较。
` // bad`
`  if  (isValid ===  true)  {`
`  // ...`
`  }`

`  // good`
`  if  (isValid)  {`
`  // ...`
`  }`

`  // bad`
`  if  (name)  {`
`  // ...`
`  }`

`  // good`
`  if  (name !==  '')  {`
`  // ...`
`  }`

7.4 三元表达式不应该嵌套，写成单行表达式
`// bad`
 `const foo = maybe1 > maybe2`
 `?  "bar"`
 `: value1 > value2 ?  "baz"  :  null;`
`//good`
`const maybeNull = value1 > value2 ?  'baz'  :  null;`
`const foo = maybe1 > maybe2 ?  'bar'  : maybeNull;`

7.5避免不必要的三元表达式语句
`// bad`
`const foo = a ? a : b;`
`const bar = c ?  true  :  false;`
`const baz = c ?  false  :  true;`

`// good`
`const foo = a || b;`
`const bar =  !!c;`
`const baz =  !c;`

8、代码块
8.1使用大括号包裹所有的多行代码块
`// bad`
`if  (test)`
`return  false;`
`// good`
`if  (test)  {`
 `return  false;`
`}`

8.2如果通过 if 和 else 使用多行代码块，把 else 放在 if 代码块闭合括号的同一行
`// bad`
`if  (test)  {`
`thing1();`
`thing2();`
`}`
`else  {`
`thing3();`
`}`

`// good`
`if  (test)  {`
`thing1();`
`thing2();`
`}  else  {`
`thing3();`
`}`

8.3如果一个 if 块总是执行一个 return 语句，后面的 else 块是不必要的。在 else if 块中的 return，可以分成多个 if 块来 return
`// bad`
`function foo() {`
  `if (x) {`
    `return x;`
  `} else {`
    `return y;`
  `}`
`}`

`// bad`
`function cats() {`
  `if (x) {`
    `return x;`
  `} else if (y) {`
    `return y;`
  `}`
`}`

`// bad`
`function dogs() {`
  `if (x) {`
    `return x;`
  `} else {`
    `if (y) {`
      `return y;`
    `}`
  `}`
`}`

`// good`
`function foo() {`
  `if (x) {`
    `return x;`
  `}`

  `return y;`
`}`

`// good`
`function cats() {`
  `if (x) {`
    `return x;`
  `}`

  `if (y) {`
    `return y;`
  `}`
`}`

`// good`
`function dogs(x) {`
  `if (x) {`
    `if (z) {`
      `return y;`
    `}`
  `} else {`
    `return z;`
  `}`
`}`

9、控制语句
9.1如果您的控制语句(if, while 的)太长或超过最大行长度，那么每个（分组）条件可以放单独一行。逻辑运算符应该放在每行起始处。
`// bad`
`if ((foo === 123 || bar === 'abc') && doesItLookGoodWhenItBecomesThatLong() && isThisReallyHappening()) {`
  `thing1();`
`}`

`// bad`
`if (foo === 123 &&`
  `bar === 'abc') {`
  `thing1();`
`}`

`// bad`
`if (foo === 123`
  `&& bar === 'abc') {`
  `thing1();`
`}`

`// bad`
`if (`
  `foo === 123 &&`
  `bar === 'abc'`
`) {`
  `thing1();`
`}`

`// good`
`if (`
  `foo === 123`
  `&& bar === 'abc'`
`) {`
  `thing1();`
`}`

`// good`
`if (`
  `(foo === 123 || bar === 'abc')`
  `&& doesItLookGoodWhenItBecomesThatLong()`
  `&& isThisReallyHappening()`
`) {`
  `thing1();`
`}`

`// good`
`if (foo === 123 && bar === 'abc') {`
  `thing1();`
`}`

10、注释
10.1多行注释使用 /** ... */
`// bad`
`// ...`
`// ...`
`// ...`
`function make(tag) {`
  `// ...`
  `return element;`
`}`

`// good`
`/**`
 `* ...`
 `* ...`
 `*/`
`function make(tag) {`

  `// ...`

  `return element;`
`}`