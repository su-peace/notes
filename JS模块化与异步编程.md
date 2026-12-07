---
title: JS 模块化与异步编程
link: note/js-modules-and-async
date: 2026-12-07T16:00:00
categories:
  - 学习笔记
tags:
  - 学习笔记
  - JavaScript
  - 异步编程
description: 梳理 ES Modules 模块化工程习惯，以及 Promise、async/await、Promise.all 与 fetch 请求的核心用法与常见坑点。
---

> [!info] AI 辅助润色说明
> 本文由个人学习笔记整理拆分而来（下篇），经 AI 辅助修正代码示例中的语法细节、优化排版并补充 Infographic 图表。上篇见 [现代 JS 核心语法与数组方法](/post/note/js-syntax-and-arrays)。

## 模块化开发（ES Modules）

真实项目为了便于维护，会把程序拆分成多个职责独立的文件，再通过 ES Modules（ESM）的 `export` 与 `import` 机制组合起来：

```txt
invoice-system/
├── main.js        # 程序入口
├── invoice.js     # 发票数据处理
├── statistics.js  # 统计功能
└── api.js         # 网络请求
```

```mermaid
graph LR
  statistics.js -->|export| main.js
  invoice.js -->|export| main.js
  api.js -->|export| main.js
```

### 命名导出与导入（`export` / `import`）

在 `statistics.js` 中使用 `export` 暴露函数或常量，这种方式称为<kbd>命名导出</kbd>：

```js
// statistics.js
export function calculateTotal(invoices) {
  return invoices.reduce((sum, invoice) => sum + invoice.amount, 0);
}

export const TAX_RATE = 0.13;
```

在 `main.js` 中用 `{}` 按名字精确导入：

```js
// main.js
import { calculateTotal, TAX_RATE } from "./statistics.js";

const invoices = [
  { id: 1, amount: 100 },
  { id: 2, amount: 200 },
];

console.log(calculateTotal(invoices));
console.log(TAX_RATE);
```

- `./` 表示当前目录，`../` 表示上一级目录
- 原生浏览器和纯 Node.js（ESM 模式）下，相对路径通常需要写全 `.js` 扩展名

### 默认导出（`export default`）

```js
// api.js
export default function getInvoices() {
  return [];
}
```

导入默认导出时**不需要大括号**，且导入方可以自由命名：

```js
import getInvoices from "./api.js";
// 或者自定义改名
import getData from "./api.js";
```

==一个模块只允许有一个默认导出，但可以有任意多个命名导出。==

> [!tip] 真实项目中的模块化工程习惯
> 1. **优先命名导出**：工具函数和业务代码尽量用命名导出，保证同名同义；只有框架约定的入口文件、路由页面或懒加载组件才用 `export default`。
> 2. **路径别名与省略后缀**：在 Vite、Next.js、Astro 等构建工具接管的项目中，通常用 `@/utils/statistics` 替代长串 `../../../`，并省略 `.js` / `.ts` 后缀。
> 3. **高频进阶语法**：
>    - `import { format as formatCurrency } from "@/utils/money"`：用 `as` 解决同名冲突
>    - `import * as stats from "@/utils/statistics"`：整体打包成命名空间对象
>    - `import type { Invoice } from "@/types/invoice"`：TypeScript 专属，仅导入类型，编译后彻底擦除
> 4. **统一出口 `index.js`**：小型工具目录可放一个 `utils/index.js` 集中转发导出，但超大型项目要避免层层嵌套导致循环依赖。
> 5. **顶部 `import` 分组顺序**：第三方依赖（`node_modules`） → 项目内部模块（`@/`） → 当前目录局部文件（`./`）。

## 异步编程

同步代码按书写顺序一步步阻塞执行，而异步编程则是**按代码顺序发起任务，按实际完成时机触发回调**。程序在等待耗时操作（定时器、文件读写、网络请求）时不会卡死，可以继续处理其他工作：

```js
console.log("第一步");

setTimeout(() => {
  console.log("第二步");
}, 1000);

console.log("第三步");
// 输出顺序：第一步 -> 第三步 -> 第二步
```

```infographic
infographic sequence-timeline-simple
data
  title JS 异步编程演进路线
  desc 从结果容器到接近同步代码的可读性，再到多任务并发控制
  items
    - label Promise（结果容器）
      desc 标准化封装未来结果，用 .then() / .catch() 链式处理
    - label async / await（语法糖）
      desc 用同步的书写方式等待异步结果，配合 try / catch 捕获异常
    - label Promise.all（并发控制）
      desc 同时发出多个互不依赖的请求，缩短整体等待时间
    - label fetch（实战网络请求）
      desc 原生返回 Promise 的 HTTP 客户端，现代前端数据交互核心
```

### Promise：异步编程的结果容器

`Promise` 本质上是一个用来装「未来结果」的标准化盒子（类似 C++ 的 `std::future`），它有且仅有三种状态：

| 状态 | 含义 | 说明 |
| :--- | :--- | :--- |
| `pending` | 等待中 | 初始状态，异步操作尚未结束 |
| `fulfilled` | 已成功 | 调用 `resolve(value)` 后进入，状态不可逆 |
| `rejected` | 已失败 | 调用 `reject(error)` 后进入，状态不可逆 |

```js
const promise = new Promise((resolve, reject) => {
  setTimeout(() => {
    const success = true;
    if (success) {
      resolve("发票数据加载完成");
    } else {
      reject(new Error("发票获取失败"));
    }
  }, 1000);
});

promise
  .then((result) => console.log(result))
  .catch((error) => console.error(error));
```

因为每次调用 `.then()` 都会返回一个新的 `Promise`，所以可以把多步异步逻辑串成一条链，最后统一用 `.catch()` 兜底捕获整条链路上的错误：

```js
fetchInvoices()
  .then((invoices) => invoices.filter((invoice) => invoice.status === "paid"))
  .then((paidInvoices) =>
    paidInvoices.reduce((sum, invoice) => sum + invoice.amount, 0)
  )
  .then((total) => console.log("已付款总金额：", total))
  .catch((error) => console.error(error));
```

### `async / await`：更易读的异步写法

当业务链条变长时，连续 `.then()` 依然不够直观。`async / await` 是 `Promise` 的语法糖：
- `async` 修饰的函数，返回值会自动包装成一个 `Promise`
- `await` 用来等待一个 `Promise` 落定，==它只暂停当前 `async` 函数内部后续代码的执行，不会阻塞整个 JS 主线程==

```js
function getInvoices() {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve([
        { id: 1, amount: 100 },
        { id: 2, amount: 200 },
      ]);
    }, 1000);
  });
}

async function main() {
  try {
    console.log("开始请求");
    const invoices = await getInvoices();
    console.log("请求完成：", invoices);
  } catch (error) {
    console.error("获取发票失败：", error);
  }
}

main();
```

### `Promise.all`：并发执行多个异步任务

如果两个请求互不依赖，逐个 `await` 会变成「串行排队」，白白浪费时间；用 `Promise.all` 可以同时发出所有请求，等最慢的那个完成再一次性解构拿结果（就像同时点奶茶和炸鸡，两家店一起做）：

```js
async function main() {
  const [users, invoices] = await Promise.all([
    getUsers(),
    getInvoices(),
  ]);

  console.log(users, invoices);
}
```

> [!note] `Promise.all` 与 `Promise.allSettled` 的区别
> - `Promise.all`：返回结果顺序与传入顺序一致；但==只要有任意一个被拒绝（rejected），整体就会立刻报错==。
> - `Promise.allSettled`：会耐心等待所有任务结束，无论成功或失败，返回每个任务的状态与结果，适合批量独立任务。

### `fetch`：向服务器请求真实数据

`fetch` 是浏览器与现代运行时自带的 HTTP 请求工具，天生返回 `Promise`。

```infographic
infographic sequence-roadmap-vertical-simple
data
  title fetch 的完整执行过程
  desc 断网或请求中断会直接 Reject；HTTP 404/500 不会自动报错，需手动检查 response.ok
  items
    - label 调用 fetch(url)
      desc 发起 HTTP 请求，返回 Promise
    - label 等待 Promise 完成
      desc 服务器返回 HTTP 响应（Response 对象）
    - label 检查 response.ok
      desc 判断 HTTP 状态码是否成功（200–299）
    - label await response.json()
      desc 异步读取并解析响应正文
    - label 得到 JavaScript 数据
      desc 可以继续使用 map、filter、reduce 处理
```

> [!warning] 为什么 `fetch` 要写两次 `await`，而且还要查 `response.ok`？
> ```js
> async function getUsers() {
>   // 第 1 次 await：拿到“快递箱”（状态码与响应头）
>   const response = await fetch("https://jsonplaceholder.typicode.com/users");
>
>   // 踩坑重点：404 / 500 不会自动抛错，必须手动检查 response.ok
>   if (!response.ok) {
>     throw new Error(`HTTP 错误：${response.status}`);
>   }
>
>   // 第 2 次 await：拆箱，把响应体流完整读出并解析为 JS 对象
>   const data = await response.json();
>   return data;
> }
> ```

除了默认的 `GET` 查询，传入第二个配置对象即可发送 `POST` 请求提交 JSON 数据：

```js
const response = await fetch("https://example.com/api/invoices", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({ amount: 100, status: "unpaid" }),
});
```
