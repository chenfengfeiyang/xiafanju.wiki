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

**3.3使用对象方法的简写.**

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

