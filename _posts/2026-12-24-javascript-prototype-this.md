---
title: 原型、类与 this
date: 2026-12-24 12:44:00 +0800
categories: [技术教程]
tags: [JavaScript, 原型, this]
---

这是「JavaScript 教程系列」卷一第 3 篇。原型链、`class`、`this` 是 JS 里最容易让人"看似懂了、一写就错"的三块。它们其实是一套机制的不同侧面，放一起讲反而清楚。

## 原型与原型链

JS 没有 Java 那种"类定义对象"的模型，它用的是**原型委托**：每个对象都有一个内部链接指向另一个对象（它的原型），查找属性时沿着这条链往上找。

```js
const proto = { greet() { return `Hi, ${this.name}` } }
const ada = Object.create(proto)
ada.name = 'Ada'

ada.greet()  // 'Hi, Ada'
```

`ada` 自己没有 `greet`，于是沿原型链找到 `proto.greet` 并调用。

```text
ada ──[[Prototype]]──> proto ──[[Prototype]]──> Object.prototype ──> null
```

查找规则：**先找自身属性，找不到就沿原型链逐级向上，直到 `null`**。

```js
ada.name           // 自身属性
ada.greet          // 来自 proto
ada.toString       // 来自 Object.prototype
ada.nonexistent    // undefined
```

### 构造函数与 prototype

`class` 出现之前，用构造函数模拟类：

```js
function Person(name) {
  this.name = name
}
Person.prototype.greet = function () {
  return `Hi, ${this.name}`
}

const p = new Person('Ada')
p.greet() // 'Hi, Ada'
```

`new` 做了四件事：

1. 创建一个新对象
2. 把它的 `[[Prototype]]` 指向 `Person.prototype`
3. 以这个对象为 `this` 调用 `Person`
4. 若构造函数没显式返回对象，返回这个新对象

方法放在 `prototype` 上而不是构造函数里，是为了**所有实例共享同一份方法**，不为每个对象重复创建函数。

## class 语法

`class` 是原型机制的语法糖，底层仍是原型链：

```js
class Person {
  constructor(name) {
    this.name = name
  }

  greet() {
    return `Hi, ${this.name}`
  }

  static of(name) {
    return new Person(name)
  }
}

class Student extends Person {
  constructor(name, school) {
    super(name)
    this.school = school
  }

  greet() {
    return `${super.greet()} I study at ${this.school}.`
  }
}

const s = new Student('Ada', 'MIT')
s.greet() // 'Hi, Ada I study at MIT.'
```

要点：

- 类方法定义在 `prototype` 上，实例共享
- `static` 方法定义在类本身，不进实例
- 子类 `constructor` 必须先调用 `super()` 才能用 `this`
- `super.method()` 调用父类原型上的同名方法
- 类声明**不会提升**（ unlike 函数声明），必须先定义再使用

### 私有字段

```js
class Counter {
  #count = 0        // 真正私有，外部无法访问
  inc() { return ++this.#count }
  get value() { return this.#count }
}
```

`#` 前缀是语言级私有，比早期用 `_count` 约定更可靠。

## this 的绑定规则

`this` 的值**取决于函数怎么被调用**，而不是定义在哪里。四条规则按优先级从高到低：

### 1. new 绑定

```js
function Foo() { this.x = 1 }
const f = new Foo()
f.x // 1，this 指向新对象
```

### 2. 显式绑定：call / apply / bind

```js
const obj = { name: 'Ada' }
function greet(prefix) {
  return `${prefix}, ${this.name}`
}

greet.call(obj, 'Hi')   // 'Hi, Ada'
greet.apply(obj, ['Hi']) // 参数以数组传
const bound = greet.bind(obj, 'Hi')
bound()                 // 'Hi, Ada'，永久绑定
```

`bind` 返回一个新函数，永久固定 `this`，常用于事件回调和定时器。

### 3. 隐式绑定：作为对象方法调用

```js
const user = {
  name: 'Ada',
  greet() { return `Hi, ${this.name}` },
}
user.greet() // 'Hi, Ada'，this 是 user
```

**方法赋值后容易丢 this**：

```js
const fn = user.greet
fn() // 'Hi, undefined'（严格模式下 this 是 undefined）
```

调用位置不再是 `user.greet()`，隐式绑定就失效了。

### 4. 默认绑定

独立函数调用时，严格模式下 `this` 是 `undefined`，非严格模式下指向全局对象。ESM 与 class 默认严格模式。

### 箭头函数是例外

箭头函数**没有自己的 `this`**，它沿用外层词法作用域的 `this`：

```js
const timer = {
  delay: 1000,
  start() {
    setTimeout(() => {
      console.log(this.delay) // 1000，沿用 start 的 this
    }, this.delay)
  },
}
```

如果用普通函数写 `setTimeout(function () { ... })`，`this` 会指向全局或 `undefined`。这也是为什么对象方法里的回调常用箭头函数。

> 反过来：**不要给箭头函数用 `call`/`apply`/`bind` 改 `this`**，它根本不吃这套；也不要拿箭头函数当构造函数。

## 常见陷阱与解法

### 回调丢 this

```js
// ❌
button.addEventListener('click', user.greet)

// ✅ 方案一：bind
button.addEventListener('click', user.greet.bind(user))

// ✅ 方案二：包装成箭头函数
button.addEventListener('click', () => user.greet())
```

### 原型方法里的属性查找

```js
const proto = { x: 1 }
const obj = Object.create(proto)
obj.x = 2
obj.x          // 2，自身属性遮蔽原型
delete obj.x
obj.x          // 1，回落到原型
```

### 判断属性是自身的还是继承的

```js
obj.hasOwnProperty('x')            // 自身属性（可能被遮蔽）
Object.hasOwn(obj, 'x')            // 更安全的 ES2022 写法
'x' in obj                         // 自身 + 原型链
```

## 组合与继承的取舍

传统继承容易造出深层继承树（`Animal → Mammal → Dog → ...`），改动牵一发动全身。JS 里更推荐**组合**：把可复用能力做成独立对象或函数，按需组合进目标对象，而不是层层继承。

```js
const canSpeak = {
  speak() { return `I say ${this.sound}` },
}
const dog = { sound: 'woof', ...canSpeak }
dog.speak() // 'I say woof'
```

现代 JS 开发中，`class` 适合领域模型（如资源客户端、状态机），而共享行为优先考虑组合与纯函数。

## 系列导航

| 位置 | 篇目 |
| --- | --- |
| 卷一 · 前一篇 | [数组、对象与内置 API]({{ '/posts/javascript-collections/' | relative_url }}) |
| 卷一 · 本篇 | 原型、类与 this |
| 卷一 · 后续 | [模块系统]({{ '/posts/javascript-modules/' | relative_url }}) · [事件循环]({{ '/posts/javascript-event-loop/' | relative_url }}) |
| 总览 | [JavaScript 学习路线总览]({{ '/posts/javascript-roadmap/' | relative_url }}) |
| 导航页 | [JavaScript 系列]({{ '/js/' | relative_url }}) |

## 踩坑与最佳实践

**以为 `this` 指向定义时的对象**。它指向**调用时**的对象，箭头函数除外。

**把对象方法直接传给回调**。用 `bind` 或箭头函数包装，否则丢 `this`。

**给箭头函数用 `bind`**。箭头函数没有自己的 `this`，绑定无效。

**用 `_field` 假装私有**。需要真正私有用 `#field`。

**为了复用写深层继承**。优先考虑组合，继承树越浅越好。

**忘记 `super()`**。子类 constructor 里访问 `this` 前必须先 `super()`。

## 小结

原型、`class`、`this` 其实是同一套机制：

- **原型链**：对象属性查找沿链向上委托，`class` 是它的语法糖
- **实例方法共享**：方法定义在 `prototype` 上，不为每个实例重复创建
- **`this` 看调用方式**：`new` > `call/apply/bind` > 对象方法 > 默认绑定；箭头函数沿用外层的 `this`
- **组合优于继承**：共享行为优先用组合与纯函数，避免深层继承树

理解这三点，再看框架里的类组件、事件处理器、工具方法就不会发怵了。下一篇讲错误处理与调试。

想深入的话，从这几个地方入手：

- [MDN：原型与原型链](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Inheritance_and_the_prototype_chain)
- [MDN：this](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/this)
- [MDN：class](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Classes)
