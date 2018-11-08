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


