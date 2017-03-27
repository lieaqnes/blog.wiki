## # JAVASCRIPT & ECMAScript 6 & ES2015 

javascript 最初由Netscape提交给标准化组织，为了合法使用采用了ECMAScript来命名这一规范。所以ECMAScript是规范，javascript是表现形式，其他的表现形式还有ActionScript Jscript

ES2015是指在2015年6月发布的ECMAScript6 版本。后来用ECMAscript6 泛指ES2015之后的版本。

## 各大浏览器的支持
http://kangax.github.io/compat-table/es6/
结论：基本支持。

## 增加特性
### let 命令
let命令不支持变量提升，因此必须先定义再使用。如果不先定义，则会有局部性死区。
不允许重复声明同一变量，即使是跟var一起。（对于for来说，有一个很有趣的点，括号中的作用域和{}中的作用域不是同一个作用域）

let的提出最大的好处是增加了局部作用域。从而同一名字的变量，内部变量不会覆盖外部变量，也不会将计数泄露为全局变量。
块级作用域的出现，实际上使得获得广泛应用的立即执行函数表达式（IIFE）不再必要了。

ES5 规定，函数只能在顶层作用域和函数作用域之中声明，不能在块级作用域声明。ES6 引入了块级作用域，明确允许在块级作用域之中声明函数。ES6 规定，块级作用域之中，函数声明语句的行为类似于let，在块级作用域之外不可引用。但是浏览器为了兼容不使用这种规范。

另外，还有一个需要注意的地方。ES6 的块级作用域允许声明函数的规则，只在使用大括号的情况下成立，如果没有使用大括号，就会报错。

### do 命令
用do获得局部作用域{}的值

### const 命令
const只读变量，必须初始化。一旦声明不会改变。
只在局部作用域生效，不进行变量提升。不能重复声明。
由于const本质是指针，指向的object可以变化，但是指针不能变化。

let命令、const命令、class命令声明的全局变量，不属于顶层对象的属性。

## 解构
let [a, b, c] = [1, 2, 3];

let [a, [b], d] = [1, [2, 3], 4];
a // 1
b // 2
d // 4

let obj = { first: 'hello', last: 'world' };
let { first: f, last: l } = obj;
f // 'hello'
l // 'world'

let {foo} = {bar: 'baz'};
foo // undefined

const [a, b, c, d, e] = 'hello';
a // "h"
b // "e"
c // "l"
d // "l"
e // "o"

let {length : len} = 'hello';
len // 5

function add([x, y]){
  return x + y;
}

add([1, 2]); // 3

## 字符串的扩展

includes() startsWith() endsWith()
repeat()
padStart() padEnd()

### 模板字符串
$('#result').append(/`
  There are <b>${basket.count}</b> items
   in your basket, <em>${basket.onSale}</em>
  are on sale!
/`);



