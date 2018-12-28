如果你没有接触过JavaScript，特别是ES6，可能需要知道以下几点要注意的地方（坑）：

* 数字没有类型，不分整数和浮点
* JavaScript中的函数是第一类的，这意味着你可以将函数作为参数或返回值
* JavaScript的对象是不同于其他语言的重要设计，它的本质是一个散列表，里面储存着键值对。下面是一个例子：

```javascript
var a = {
    apple: 1,
    pear: 2
};
console.log(a.apple);   // 1
console.log(a['pear']); // 2
a.orange = 3;
console.log(a.orange);  // 3
console.log(a.banana);  // undefined
a.pineapple = (a, b) => a * b;
a.palm = function(a, b) {return a * b;};
a.pineapple(1, 2);      // 返回 2
a.palm(3, 4);           // 返回 12
```

  比较有趣的是下面一些例子，可以说明lambda和函数对象的区别：

```javascript
a.pineapple = () => this;
a.palm = function () {return this;}
a.pineapple();          // 返回 Window，如果在浏览器中；
a.palm();               // 返回 a
```

## 对象创建与构造器

* 创建一个新对象除了可以直接写成对象外，还可以使用构造器。构造器是一个普通函数，没什么特别的，只是有`this`这样的指针用来赋值从这个构造器创建的新对象的
```javascript
function Fruit(name, color) {
    this.name   = name;
    this.color  = color;
    this.getName    = function () {return this.name;}
    function getColor() {return this.color;}
    var temp = getColor;
    this.getColor = temp;
    return 'I love ' + color + ' ' + name;
}
var redApple = new Fruit('apple', 'red');   // 创建一个 redApple 对象
Fruit('banana', 'yellow');                  // 当普通函数用，返回一个字符串
                                            // 但是此时的 this 指向全局作用域（窗口）
console.log(name);                          // 是的，你上一步调用中 this.name = name 中的 this 是 window，
                                            // 所以这句话会打印 banana
```

## 全等判别

* 表达二者全等的时候使用`===`，而不要用`==`。JavaScript的`==`是一个很神奇的设计缺陷。JavaScript的类型转换很迷，而`==`将先做类型转换再做比较。
* `var`声明变量的作用域是整个函数，而不是块作用域。这点非常坑。块作用域请用`let`。

  举例来说：

```javascript
// 随便开一个浏览器窗口，或用Node.js，测试以下代码：
function a(arg) {
    if(arg) {
        var b = 1;
    }
    if(arg) {
        console.log(b);
    }
}
a(true);

// 对比下面的行为：
function a(arg) {
    if(arg) {
        let b = 1;
    }
    if(arg) {
        console.log(b);
    }
}
a(true);
```

  结果就是上面的没报错，下面报错了。原因就是`var`是函数作用域声明，`let`是块作用域声明。