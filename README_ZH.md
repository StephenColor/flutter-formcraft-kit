# FormCraft Kit for Flutter

[English](README.md) | **简体中文**

**一个真正靠得住的多步表单引擎：异步校验不会抢跑，草稿能跨重启恢复，审核页开箱即用。**

<p align="center">
  <img src="showcase/screens-overview.png" alt="九张界面：草稿续填、已填写步骤、校验错误、异步检查中、深色模式、偏好选择、浅色与深色审核页、320dp 窄屏" width="880">
</p>

本仓库是公开展示页。源码是商业套件，在
[Gumroad — $2.90](https://stephencolor.gumroad.com/l/flutter-formcraft-kit) 与
[Codester](https://www.codester.com/items/78028/formcraft-kit-flutter-multi-step-form-engine) 出售。这里没有任何 `.dart` 文件。

---

## 这套件专门消灭的三个坑

多步表单在真正交到用户手上之前，看起来都是「已经解决了」的问题。

**一、会撒谎的校验。** 用户点「继续」时，邮箱检查其实还在路上，表单带着一个即将被服务端打回的答案前进了。
FormCraft 会等待屏幕上这个值对应的检查结果，并把用户重新输入之后才返回的旧结论丢弃。

**二、会漂移的草稿。** 用户在第 3 步关闭应用，你发版改了字段名。草稿现在对应一个不存在的表单 —— 更糟的是，
它看起来对应上了，却悄悄丢掉一半答案。FormCraft 的草稿带明确的 `schemaVersion` 和安全的恢复路径；
版本不一致的草稿会被忽略，而不是半吊子地套用。

**三、没人做的审核页。** 用户无法核对输入，客服收到「邮编填错了」的邮件。`FormCraftSummary`
由渲染向导的同一套 spec 生成，因此不可能与表单脱节。

<p align="center">
  <img src="showcase/screen-3-step-errors.png" width="270" alt="校验错误与提示条">
  <img src="showcase/screen-4-checking.png" width="270" alt="服务区域异步检查中">
  <img src="showcase/screen-7-review.png" width="270" alt="生成的审核页">
</p>

## 包含什么

- **声明式 Schema。** `StepSpec` 与 `FormFieldSpec`：十种字段（单行、多行、邮箱、电话、数字、单选、多选、开关、日期、同意），
  `visibleWhen` 条件字段，自定义规则与自定义审核格式化。
- **一个控制器，而不是一个框架。** `FormCraftController` 是 `ChangeNotifier`：步骤导航、逐步与全量校验、
  同步与防抖异步规则、错误表、单次提交、草稿自动保存与恢复。不依赖任何状态管理库。
- **一个向导组件。** `FormCraftWizard` 渲染进度头部、分段指示、「n 个字段需要处理」提示条、字段与底部栏。
  它是一个不依赖 `Navigator` 的 `Scaffold`，可放在 `Navigator`、`go_router` 或自定义壳里。
- **草稿与续填。** 防抖自动保存、带 schema 版本的 JSON 草稿、需要你实现的 `FormCraftStore` 接口
  （对 `shared_preferences` 或文件），以及「21 分钟前保存 · 第 3/4 步」的续填卡片。
- **示例应用。** *Harbor*：四步租房申请，含模拟的服务区域邮编检查、草稿续填、审核与成功编号。

<table>
  <tr>
    <td><img src="showcase/screen-1-home-resume.png" width="220" alt="首页与已存草稿"></td>
    <td><img src="showcase/screen-5-household-dark.png" width="220" alt="深色模式选项卡"></td>
    <td><img src="showcase/screen-6-preferences.png" width="220" alt="多选筛选块"></td>
    <td><img src="showcase/screen-9-narrow-320.png" width="220" alt="320dp 大字号"></td>
  </tr>
</table>

## 质量

| | |
| --- | --- |
| 依赖 | 仅 Flutter SDK —— 零第三方 pub 包 |
| 静态检查 | `flutter analyze` —— 无问题 |
| 测试 | **282** 项，全部通过 |
| 布局 | 320dp、2.0× 与 3.0× 字号、RTL、键盘弹出 |
| 主题 | 浅色与深色、两种明暗的状态栏样式、48dp 触控目标 |
| 平台 | iOS、Android、Web、macOS、Windows、Linux |

测试覆盖控制器（导航、拦截、单次提交、重置）、全部校验器、草稿 JSON 往返与损坏输入、防抖时序、迟到的异步结果、
320dp 下 2.0×/3.0× 字号的浅色/深色/RTL 组件树，以及从首页到写入草稿的完整示例流程。
交付的 ZIP 在干净目录中重新跑过测试。

## 购买

- **Gumroad** —— [FormCraft Kit for Flutter，$2.90](https://stephencolor.gumroad.com/l/flutter-formcraft-kit)
- **Codester** —— [FormCraft Kit - Flutter Multi-Step Form Engine](https://www.codester.com/items/78028/formcraft-kit-flutter-multi-step-form-engine)：Regular 或 Extended 授权
- **授权** —— 商业授权：无限应用、可修改、可闭源发布；不得转售源码。

<p align="center">
  <img src="showcase/cover-1280x720.png" alt="FormCraft Kit for Flutter" width="880">
</p>

---

Flutter 与 Dart 是 Google LLC 的商标。本套件与 Google 无关联。
