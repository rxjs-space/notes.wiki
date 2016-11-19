

## __proto__属性 与 \[\[Prototype]]内部属性
__proto__属性是指针
指针指向\[\[Prototype]]

## prototype属性
是构造函数的一个属性，用来在new的时候，构造实例，并作为实例的\[\[Prototype]]

要成为一个构造函数，要求：
Foo.prototype.constructor
Foo.prototype.__proto__

function expression, function statement, arrow function


## some methods
instanceof typeof getPrototypeOf setPrototypeOf

## 案例 - 单线继承
Vehicle -> Car -> SUV -> var suv = new SUV()

suv.__proto__ === SUV.prototype
SUV.prototpe.__proto__ === Car.prototype
Car.prototype.__proto__ === Vehicle.prototype
Vehicle.prototype.__proto__ === Object.prototype
Object.prototype.__proto__ === null

Vehicle.__proto__ === Function.prototype
Function.prototype.__proto__ === Object.prototype
Object.prototype.__proto__ === null

## 案例 - 多重继承

## 参考
[`Object.prototype.__proto__` - MDN][]  
[双重方括号 - 内部属性][]  


[`Object.prototype.__proto__` - MDN]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/proto
[双重方括号 - 内部属性]: http://stackoverflow.com/questions/17174786/what-is-the-significance-of-the-double-brackets-for-the-prototype-property-i