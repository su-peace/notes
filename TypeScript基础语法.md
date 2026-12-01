---
title: TypeScript 基础语法笔记
tags: [TypeScript, 学习笔记]
created: 2026-12-01
---

# TypeScript 基础语法笔记

```infographic
infographic hierarchy-mindmap-branch-gradient-capsule-item
data
  title TypeScript 基础语法总览
  desc 核心类型系统、泛型与接口函数知识结构
  items
    - label TypeScript 基础
      children
        - label 基本类型
          children
            - label 原始类型
            - label 四个特殊类型
            - label 字面量与枚举
        - label 泛型
          children
            - label 类型推断与显式指定
            - label 箭头函数防冲突写法
        - label 接口与函数
          children
            - label interface 与 type 对比
            - label 函数输入输出约束
        - label 常用语法 Tips
          children
            - label 可选参数与剩余参数
            - label typeof 与类型断言
```

## 1. 基本类型

### 1.1 原始类型

TypeScript 的原始类型与 JavaScript 基本一致，包括 `string`、`number`、`boolean`、`null`、`undefined`、`symbol`、`bigint`。

- **`string` / `number` / `boolean`**：用法与 JS 一致。`number` 不区分整数和浮点数，`NaN`、`Infinity` 以及二进制、十六进制字面量都属于 `number` 类型。
- **`bigint`**：用于表示超过 `number` 安全范围（`2^53 - 1`）的整数，写法是在数字末尾加 `n`。

```ts
let cur: bigint = 9007199254740991n;
// 也可以交给 TS 自动类型推断
let curAuto = 9007199254740991n;
```

- **`null` 与 `undefined`**：在 TS 中属于独立类型，且只能赋值为自身。
  - `null` 表示明确为空；
  - `undefined` 表示未赋值或缺失（常用于表示系统默认行为）。
- **`symbol`**：用于创建独一无二（具备唯一性）的标识符，常用作对象的私有属性键。

```ts
let n: null = null;
let u: undefined = undefined; // null 和 undefined 类型只能赋值为自身

let sym: symbol = Symbol("id");
let sym1: symbol = Symbol("id");
console.log(sym === sym1); // false，即使描述参数一致，两者也是完全不同的值
```

### 1.2 四个特殊类型

```infographic
infographic list-grid-badge-card
data
  title TypeScript 四个特殊类型
  desc 从宽松到严格的类型边界对比
  items
    - label any
      desc 放弃类型检查，所有类型放行，易引入运行时 bug
    - label unknown
      desc 安全版 any，接收任意类型，使用前必须先收窄类型
    - label void
      desc 表示函数无返回值，常用于只执行副作用的函数
    - label never
      desc 永远不会发生的值，用于抛异常、死循环与穷尽检查
```

| 类型 | 含义与特点 | 常见场景 |
| :--- | :--- | :--- |
| `any` | 放弃类型检查，所有类型都放行，但容易埋下运行时 bug | 渐进式迁移旧 JS 代码、临时兜底（尽量少用） |
| `unknown` | 安全版本的 `any`，可接收任意类型，但使用前必须先做类型检查 | 接收外部不确定数据（如 API 响应、反序列化结果） |
| `void` | 表示函数没有返回值（可写 `return;` 或不写，返回具体值会报错） | 只执行副作用的函数（如打印日志、修改状态） |
| `never` | 表示永远不会发生的值 | 抛出异常的函数、死循环、穷尽性检查 |

```ts
let x: unknown = "ts";

if (typeof x === "string") {
  x.trim(); // unknown 类型在使用前必须收窄类型才能通过编译
}
```

### 1.3 字面量类型与枚举

**字面量类型**将值限定为具体的常量，常与联合类型配合使用来代替枚举：

```ts
type Status = "pending" | "success" | "error";
```

**枚举（`enum`）**用于给一组常量起名字，分为数字枚举和字符串枚举：

```ts
// 数字枚举：默认从 0 开始自增
enum Direction {
  Up,
  Down,
  Left,
  Right,
}

// 字符串枚举：需要为每个成员显式赋值
enum Role {
  Admin = "ADMIN",
  User = "USER",
}
```

> [!tip] 实践建议
> 日常开发中，通常优先用联合字面量类型（如 `type Role = "ADMIN" | "USER"`）或 `as const` 对象代替 `enum`，生成的 JS 代码更轻量，也更利于 Tree-shaking。

## 2. 泛型 `<T>`

泛型用于把类型参数化，让函数或数据结构在保持类型安全的同时支持复用。

```ts
function identity<T>(arg: T): T {
  return arg;
}

// 1. 类型推断（推荐）
const str = identity("Hello");

// 2. 显式指定类型参数
const num = identity<number>(62);
```

在箭头函数中（尤其是 `.tsx` 文件里），为了避免 `<T>` 与 JSX 标签语法冲突，通常在类型参数后加一个尾随逗号 `<T,>`：

```ts
// 箭头函数可以理解为 lambda 函数
const getFirst = <T,>(arr: T[]): T | undefined => arr[0];
```

## 3. 接口、类型别名与函数

### 3.1 接口（`interface`）与类型别名（`type`）

```infographic
infographic compare-binary-horizontal-badge-card-arrow
data
  title interface vs type 核心对比
  desc 对象结构定义与灵活类型别名的选型参考
  items
    - label interface 接口
      desc 专注定义对象与数据结构形状
      children
        - label 支持声明合并
          desc 同名 interface 会自动合并属性
        - label 支持 extends 继承
          desc 适合面向对象与层级扩展
        - label 可声明方法签名
          desc 只声明不实现，交由对象或类实现
    - label type 类型别名
      desc 为任意类型取别名，表达力更灵活
      children
        - label 支持联合与交叉类型
          desc 如 string | number
        - label 支持字面量与元组
          desc 如固定常量或定长数组
        - label 适合替代枚举
          desc 配合联合字面量更轻量
```

- **`interface`**：主要用于定义对象/数据结构形状，支持**声明合并**与 `extends` 继承。
- **`type`**：更加灵活，相当于给任意类型（联合类型、字面量、元组等）起别名。

```ts
interface User {
  readonly id: number; // 只读属性
  name: string;
  age?: number;        // 可选属性
}

type ID = string | number;           // 联合类型
type ApiVersion = "v2";              // 字面量类型
type NumberTuple = [number, number]; // 元组类型
```

接口中可以声明方法签名，但不能写具体实现，实现交给符合该接口的对象或类：

```ts
// 接口声明
interface Greeter {
  name: string;
  sayHi(target: string): void;
  getAge: () => number;
}

// 具体实现
const alice: Greeter = {
  name: "Alice",
  sayHi(target) {
    console.log(`Hi, ${target}`);
  },
  getAge: () => 20,
};
```

### 3.2 函数类型标注

函数的核心作用是约束输入与输出。参数类型通常需要手动标注，返回值类型可以显式写出，也可以交给 TS 自动推断。

```ts
// 显式标注返回值类型
function add(a: number, b: number): number {
  return a + b;
}

// 交给 TS 自动推断返回值类型（推断为 number）
function sub(a: number, b: number) {
  return a - b;
}

// 箭头函数写法
const greet = (name: string) => {
  return `Hello, ${name}`;
};
```

## 4. 常用语法 Tips

- **`const` 是声明符而非修饰符**：不能与其他声明符混用，例如 `const let cur = 1;` 无法通过编译。
- **可选参数（`?`）**：如 `cur?: number`，表示该参数可传可不传，必须放在必填参数之后。加上 `?` 后，`cur` 的类型会自动变为 `number | undefined`（不传时值为 `undefined`）。
- **剩余参数（`...`）**：如 `...nums: number[]`（也可写作 `Array<number>`），用于把传入的多个独立参数收集为一个数组，必须放在参数列表的末尾。
- **类型查询（`typeof`）**：在类型位置使用 `typeof 变量` 可以直接提取已有变量的类型。
- **类型断言（`as`）**：告诉编译器按指定类型来理解某个值，仅在编译阶段生效，不会做运行时类型转换。

```ts
let num: number;
num = "hello" as any; // 类型断言为 any，绕过编译期类型检查
```

> [!warning] 注意
> 使用 `as any` 会关闭类型保护，容易在运行时引发错误，仅在确信类型安全或万不得已时使用。
