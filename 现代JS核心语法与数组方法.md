---
title: 现代 JS 核心语法与数组方法
link: note/js-syntax-and-arrays
date: 2026-12-07T15:59:00
categories:
  - 学习笔记
tags:
  - 学习笔记
  - JavaScript
description: 梳理现代 JavaScript 中的箭头函数、解构赋值、展开运算符与 map/filter/reduce 数组高阶方法，并修正常见易错写法。
---

> [!info] AI 辅助润色说明
> 本文由个人学习笔记整理拆分而来（上篇），经 AI 辅助修正代码示例中的语法细节、优化排版并补充 Infographic 图表。下篇见 [JS 模块化与异步编程](/post/note/js-modules-and-async)。

## 箭头函数与回调函数

函数的作用，是把一段可以复用的逻辑封装起来按需调用。但在现代 JS 开发中，函数经常需要作为数据在各处传递（比如传给数组方法或异步回调），传统 `function` 写法就会显得比较冗长。

这时候就可以用**箭头函数**，它的定位类似于其他语言里的 Lambda 表达式：

```js
const numbers = [100, 200, 300];

// 传统匿名函数写法
const result = numbers.map(function (number) {
  return number * 2;
});

// 箭头函数简写：只有一条返回表达式时，可省略大括号和 return
const double = (number) => number * 2;
```

不同参数数量下的常见写法：

```js
// 无参数：保留空括号
const sayHi = () => {
  console.log("Hello");
};

// 多参数：用括号包起来
const add = (a, b) => a + b;
```

> [!warning] 箭头函数与普通函数的核心区别
> 普通函数的 `this` 由**调用方式**决定，例如调用 `user.sayHi()` 时，`this` 指向 `user`。
> 而箭头函数==没有自己的 `this` 指针==（它会直接沿用外层作用域的 `this`），也没有 `arguments` 对象，因此**不能用作构造函数**，一般也不建议直接用作对象方法。

当需要把函数作为参数传给另一个函数（即**回调函数**）时，优先推荐使用箭头函数，代码会清爽很多：

```js
const doubled = numbers.map((n) => n * 2);
```

## 解构赋值

解构赋值可以拆成两个动作来理解：**拆开结构 + 存进变量**。你可以把它想象成「等号左边照着右边的形状画个模具」，JS 会自动把对应格子里的属性值或数组元素填进变量里。

### 对象解构

对象解构按**属性名**匹配，顺序无关：

```js
const user = {
  id: 1001,
  name: "Alice",
  age: 20,
  email: "alice@example.com",
};

// 直接提取同名属性
const { name, email } = user;

// 重命名变量（原属性名: 新变量名）
const { name: userName } = user;
```

如果属性可能不存在，可以顺手指定默认值。但要注意：==只有属性值为 `undefined` 时默认值才会生效==，`null` 不会触发默认值：

```js
const user = { name: "Alice" };
const { name: uName, age = 20 } = user; // age === 20

const customer = { age: null };
const { age: customerAge = 18 } = customer;
console.log(customerAge); // null（不会变成 18）
```

### 数组解构

数组解构按**位置顺序**对号入座，支持跳过元素和收集剩余元素：

```js
const scores = [12, 34, 56, 31, 54];

// 按位置依次取出
const [first, second] = scores; // 12, 34

// 跳过中间元素
const [a, , c] = scores; // 12, 56

// 获取剩余元素
const [head, ...others] = scores;
// head === 12
// others === [34, 56, 31, 54]
```

> [!tip] 解构赋值的三个高频实战用法
> 1. **重命名变量**：`const { name: userName } = user;`
> 2. **设置默认值**：`const [role = "普通用户"] = roles;`
> 3. **函数参数直接解构**（前后端接口数据处理极常用）：
> ```js
> function sendWelcome({ name, email }) {
>   console.log(`发送欢迎邮件给 ${name} (${email})`);
> }
>
> sendWelcome(user);
> ```

## 展开运算符与深浅拷贝

展开运算符 `...` 的作用是把数组或对象的「外壳」拆开，把里面的内容原样铺出来。最常见的场景是合并数组或对象：

```js
const a = [100, 200];
const b = [300, 400];

// 展开后合并（比传统的 a.concat(b) 更直观）
const all = [...a, ...b]; // [100, 200, 300, 400]
```

```infographic
infographic compare-binary-horizontal-badge-card-arrow
data
  title 剩余参数 vs 展开运算符（都是 ...，方向相反）
  desc 语法符号完全相同，但出现的上下文与数据流向完全相反
  items
    - label 剩余参数（Rest）
      children
        - label 核心作用：多变一（把多个离散参数打包成数组）
        - label 位置限制：必须放在参数列表最后一位，且只能用一次
    - label 展开运算符（Spread）
      children
        - label 核心作用：一变多（把数组或对象拆开铺平）
        - label 位置限制：可在字面量或传参的任意位置多次使用
```

> [!warning] 注意：展开运算符只做浅拷贝
> `{ ...obj }` 或 `[...arr]` 只会复制第一层的属性或引用。如果里面嵌套了子对象，复制过去的是指向同一块内存的地址，修改嵌套属性会影响原对象。
> 现代 JS 原生提供了深拷贝函数 `structuredClone(obj)`，可以直接安全地拷贝深层嵌套结构。

## 数组高阶方法

JS 的数组在用法上更接近 C++ 里的 `std::vector`（动态长度），配合箭头函数使用 `map`、`filter`、`reduce` 是日常数据处理的核心三件套。

```infographic
infographic list-grid-badge-card
data
  title 数组三大高阶方法速览
  desc 均不修改原数组，通过回调函数完成数据转换、筛选与聚合
  items
    - label map（转换数据）
      desc 一对一加工每个元素，返回长度相同的新数组
      icon mdi/swap-horizontal
    - label filter（筛选数据）
      desc 按布尔条件过滤元素，返回长度 <= 原数组的子集
      icon mdi/filter-outline
    - label reduce（累积汇总）
      desc 将整个数组逐步浓缩为单个结果（数值、对象等）
      icon mdi/sigma
```

### 1. `map`：一对一转换数据

把数组里的每个元素按规则加工后，返回一个**等长的新数组**：

```js
const invoices = [
  { id: 1, amount: 100 },
  { id: 2, amount: 200 },
  { id: 3, amount: 300 },
];

// 写法 1：直接取属性
const amounts = invoices.map((invoice) => invoice.amount);

// 写法 2：map + 参数解构（更简洁）
const amounts2 = invoices.map(({ amount }) => amount);
// 结果均为：[100, 200, 300]
```

> [!note] `map` 的底层回调参数
> `map` 回调函数的完整参数列表为 `(value, index, array)`，JS 在底层遍历时会自动传入当前元素、下标索引以及原数组引用，按需接收即可。

### 2. `filter`：按条件筛选数据

逐个检查数组元素，回调函数返回 `true` 的留下、返回 `false` 的丢弃，组成一个新数组：

```js
const invoices = [
  { id: 1, amount: 100, status: "paid" },
  { id: 2, amount: 200, status: "unpaid" },
  { id: 3, amount: 300, status: "paid" },
  { id: 4, amount: 400, status: "unpaid" },
];

const paidInvoices = invoices.filter((invoice) => invoice.status === "paid");
```

记住 `filter` 的三条铁律：
- **长度只减不增**：返回数组长度一定在 `0` 到原数组长度之间
- **只管留不留，不管变不变**：不会修改元素本身的结构或类型
- **不改变原数组**：返回的是新数组（元素为对象时仍是浅拷贝引用）

### 3. `reduce`：累积与汇总

`reduce` 接收两个参数——**回调函数**与**初始值**，每次执行回调函数后的返回值，都会作为下一次迭代的「累计值」，最终把整组数据浓缩成一个结果：

```js
const amounts = [100, 200, 300, 400];

const total = amounts.reduce((sum, amount) => {
  return sum + amount;
}, 0); // 初始值为 0，结果：1000
```

`reduce` 不止能求和，还可以用来按字段**分组统计**（初始值传空对象 `{}`）：

```js
const invoices = [
  { id: 1, status: "paid" },
  { id: 2, status: "unpaid" },
  { id: 3, status: "paid" },
  { id: 4, status: "paid" },
];

const statistics = invoices.reduce((result, invoice) => {
  result[invoice.status] = (result[invoice.status] || 0) + 1;
  return result;
}, {});

// 得到的是一个统计对象：{ paid: 3, unpaid: 1 }
```
