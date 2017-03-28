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
$('#result').append(`
  There are <b>${basket.count}</b> items
   in your basket, <em>${basket.onSale}</em>
  are on sale!
`);

## 数值的扩展

// ES5的写法
parseInt('12.34') // 12
parseFloat('123.45#') // 123.45

// ES6的写法
Number.parseInt('12.34') // 12
Number.parseFloat('123.45#') // 123.45

5.551115123125783e-17 < Number.EPSILON
ES6引入了Number.MAX_SAFE_INTEGER和Number.MIN_SAFE_INTEGER这两个常量，用来表示这个范围的上下限。
Number.isSafeInteger()则是用来判断一个整数是否落在这个范围之内。

Math.trunc方法用于去除一个数的小数部分，返回整数部分。

Math.sign方法用来判断一个数到底是正数、负数、还是零。

Math.cbrt方法用于计算一个数的立方根。

Math.imul方法返回两个数以32位带符号整数形式相乘的结果，返回的也是一个32位的带符号整数。

Math.expm1(x)返回ex - 1，即Math.exp(x) - 1。

Math.log1p(x)方法返回1 + x的自然对数，即Math.log(1 + x)。如果x小于-1，返回NaN。

Math.log10(x)返回以10为底的x的对数。如果x小于0，则返回NaN。

### ES6新增了6个三角函数方法。

Math.sinh(x) 返回x的双曲正弦（hyperbolic sine）
Math.cosh(x) 返回x的双曲余弦（hyperbolic cosine）
Math.tanh(x) 返回x的双曲正切（hyperbolic tangent）
Math.asinh(x) 返回x的反双曲正弦（inverse hyperbolic sine）
Math.acosh(x) 返回x的反双曲余弦（inverse hyperbolic cosine）
Math.atanh(x) 返回x的反双曲正切（inverse hyperbolic tangent）

### ES2016 新增了一个指数运算符（**）。

2 ** 2 // 4 => 2*2 

指数运算符与Math.pow的实现不相同，对于特别大的运算结果，两者会有细微的差异。

## 数组的扩展
Array.of方法用于将一组值，转换为数组。
[1, 2, 3, 4, 5].copyWithin(0, 3)

数组实例的find()和findIndex()

['a', 'b', 'c'].fill(7, 1, 2)
// ['a', 7, 'c']

数组实例的entries()，keys()和values()

Array.prototype.includes方法返回一个布尔值，表示某个数组是否包含给定的值，与字符串的includes方法类似。

## 函数的扩展
### 默认值
function Point(x = 0, y = 0) {
  this.x = x;
  this.y = y;
}

var p = new Point();
p // { x: 0, y: 0 }

function foo(x = 5, y = 6) {
  console.log(x, y);
}

foo(undefined, null)
// 5 null

指定了默认值以后，函数的length属性，将返回没有指定默认值的参数个数。也就是说，指定了默认值后，length属性将失真。

如果设置了默认值的参数不是尾参数，那么length属性也不再计入后面的参数了。

(function (a = 0, b, c) {}).length // 0
(function (a, b = 1, c) {}).length // 1

ES6 引入 rest 参数（形式为“...变量名”），用于获取函数的多余参数，这样就不需要使用arguments对象了。

扩展运算符（spread）是三个点（...）。它好比 rest 参数的逆运算，将一个数组转为用逗号分隔的参数序列。

箭头函数有几个使用注意点。

（1）函数体内的this对象，就是定义时所在的对象，而不是使用时所在的对象。

（2）不可以当作构造函数，也就是说，不可以使用new命令，否则会抛出一个错误。

（3）不可以使用arguments对象，该对象在函数体内不存在。如果要用，可以用Rest参数代替。

（4）不可以使用yield命令，因此箭头函数不能用作Generator函数。

函数绑定运算符是并排的两个双冒号（::），双冒号左边是一个对象，右边是一个函数。该运算符会自动将左边的对象，作为上下文环境（即this对象），绑定到右边的函数上面。

### 尾调用优化优化

## 对象的扩展
方法的 name 属性
Object.is() 
Object.assign() 

var v1 = 'abc';
var v2 = true;
var v3 = 10;

var obj = Object.assign({}, v1, v2, v3);
console.log(obj); // { "0": "a", "1": "b", "2": "c" }

