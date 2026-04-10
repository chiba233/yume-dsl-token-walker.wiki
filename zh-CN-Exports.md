# 导出一览

[首页](Home) | [解释 API](zh-CN-Interpret)

完整导出参考。详细文档请点击链接前往对应 wiki 页面。

## 同步

| 导出 | 类别 | 说明 | 详情 |
|------|------|------|------|
| `interpretText` | 函数 | 解析 DSL 文本 + 一步解释 | [解释 API](zh-CN-Interpret#30-秒上手) |
| `interpretTokens` | 函数 | 遍历 token 树并 yield 输出节点 | [解释 API](zh-CN-Interpret#完整签名参考) |
| `flattenText` | 函数 | 从 token value 中提取纯文本 | [解释 API](zh-CN-Interpret#demo-3输出纯文本搜索索引--预览) |
| `createRuleset` | 辅助 | 恒等函数，提供类型推断 | [解释 API](zh-CN-Interpret#辅助函数速查) |
| `fromHandlerMap` | 辅助 | 从 handler record 构建 `interpret` | [解释 API](zh-CN-Interpret#辅助函数速查) |
| `dropToken` | 辅助 | 不产生任何输出的 handler | [解释 API](zh-CN-Interpret#辅助函数速查) |
| `unwrapChildren` | 辅助 | 直接透传子节点的 handler | [解释 API](zh-CN-Interpret#辅助函数速查) |
| `wrapHandlers` | 辅助 | 给每个 handler 套统一包装 | [解释 API](zh-CN-Interpret#辅助函数速查) |
| `debugUnhandled` | 辅助 | 将未处理 token 渲染为占位符 | [解释 API](zh-CN-Interpret#onunhandled-策略) |
| `collectNodes` | 辅助 | `Array.from` 语法糖 | [解释 API](zh-CN-Interpret#辅助函数速查) |

## 结构查询

| 导出 | 类别 | 说明 | 详情 |
|------|------|------|------|
| `findFirst` | 函数 | DFS——第一个匹配节点 | [结构查询](zh-CN-Structural-Query#findfirst第一个匹配) |
| `findAll` | 函数 | DFS——所有匹配节点 | [结构查询](zh-CN-Structural-Query#findall所有匹配) |
| `walkStructural` | 函数 | DFS——带上下文访问每个节点 | [结构查询](zh-CN-Structural-Query#walkstructural遍历每个节点) |
| `nodeAtOffset` | 函数 | 按偏移量定位最深节点 | [结构查询](zh-CN-Structural-Query#nodeatoffset最深节点定位) |
| `nodePathAtOffset` | 函数 | 从根到最深命中节点的完整路径 | [结构查询](zh-CN-Structural-Query#nodepathatoffset完整路径) |
| `enclosingNode` | 函数 | 按偏移量定位最深标签节点 | [结构查询](zh-CN-Structural-Query#enclosingnode最深标签定位) |

## Lint

| 导出 | 类别 | 说明 | 详情 |
|------|------|------|------|
| `lintStructural` | 函数 | 运行规则，返回排序后的诊断 | [Lint](zh-CN-Lint#lintstructural-工作流程) |
| `applyLintFixes` | 函数 | 原子化应用可修复的诊断 | [Lint](zh-CN-Lint#applylintfixes-工作原理) |

## 结构切片

| 导出 | 类别 | 说明 | 详情 |
|------|------|------|------|
| `parseSlice` | 函数 | 局部重解析 + 位置映射（可选 `fullTree` 用于 shorthand 回退优化） | [结构切片](zh-CN-Structural-Slice) |

## 增量语法糖

| 导出 | 类别 | 说明 | 详情 |
|------|------|------|------|
| `toSliceEdit` | 函数 | 将 `SourceSpan` 转为 `IncrementalEdit` | [增量语法糖](zh-CN-Incremental-Sugar#tosliceeditspan-newtext) |
| `replaceSliceText` | 函数 | 按 span 偏移量做纯字符串替换 | [增量语法糖](zh-CN-Incremental-Sugar#replaceslicetextsource-span-newtext) |
| `createSliceSession` | 函数 | 创建增量 session | [增量语法糖](zh-CN-Incremental-Sugar#createslicesessionsource-options-sessionoptions) |
| `applyIncrementalEditBySpan` | 函数 | 对 session 应用 span 编辑 | [增量语法糖](zh-CN-Incremental-Sugar#applyincrementaleditbyspansession-span-newtext-options) |


## 异步

| 导出 | 类别 | 说明 | 详情 |
|------|------|------|------|
| `interpretTextAsync` | 函数 | 异步解析 + 解释 | [异步解释 API](zh-CN-Async-Interpret) |
| `interpretTokensAsync` | 函数 | 异步 token 树遍历 | [异步解释 API](zh-CN-Async-Interpret) |
| `fromAsyncHandlerMap` | 辅助 | `fromHandlerMap` 的异步版 | [异步解释 API](zh-CN-Async-Interpret#异步辅助函数) |
| `wrapAsyncHandlers` | 辅助 | `wrapHandlers` 的异步版 | [异步解释 API](zh-CN-Async-Interpret#异步辅助函数) |
| `collectNodesAsync` | 辅助 | 收集 `AsyncIterable` 为数组 | [异步解释 API](zh-CN-Async-Interpret#异步辅助函数) |

## 类型

### 解释（同步）

| 类型 | 是什么 | 详情 |
|------|--------|------|
| `InterpretRuleset<TNode, TEnv>` | 传给 `interpretTokens` 的规则集——`createText`、`interpret`、`onUnhandled?`、`onError?` | [解释 API](zh-CN-Interpret#interpretruleset) |
| `InterpretResult<TNode>` | `interpret` 的返回类型——5 种变体：`nodes`、`text`、`flatten`、`unhandled`、`drop` | [解释 API](zh-CN-Interpret#你的-interpret-函数返回什么) |
| `ResolvedResult<TNode>` | `InterpretResult` 去掉 `unhandled`——`onUnhandled` 策略函数的返回类型 | [解释 API](zh-CN-Interpret#interpretruleset) |
| `InterpretHelpers<TNode, TEnv>` | 传给 `interpret` 的对象——`interpretChildren`、`flattenText`、`env` | [解释 API](zh-CN-Interpret#interprethelpers) |
| `UnhandledStrategy<TNode, TEnv>` | `"throw" \| "flatten" \| "drop" \| function`——如何处理未处理的 token | [解释 API](zh-CN-Interpret#onunhandled-策略) |
| `TokenHandler<TNode, TEnv>` | 单个同步 handler 函数的简写：`(token, helpers) => ResolvedResult` | [解释 API](zh-CN-Interpret#辅助函数速查) |
| `TextResult` | `{ type: "text"; text: string }`——`debugUnhandled` 回调的返回类型 | [解释 API](zh-CN-Interpret#辅助函数速查) |

### 解释（异步）

| 类型 | 是什么 | 详情 |
|------|--------|------|
| `AsyncInterpretRuleset<TNode, TEnv>` | `InterpretRuleset` 的异步版——`interpret` 可返回 `Promise` | [异步解释 API](zh-CN-Async-Interpret#asyncinterpretruleset) |
| `AsyncInterpretResult<TNode>` | 和 `InterpretResult` 类似但 `nodes` 可以是 `AsyncIterable` | [异步解释 API](zh-CN-Async-Interpret#asyncinterpretresult) |
| `AsyncResolvedResult<TNode>` | `AsyncInterpretResult` 去掉 `unhandled` | [异步解释 API](zh-CN-Async-Interpret#类型参考) |
| `AsyncInterpretHelpers<TNode, TEnv>` | 和 `InterpretHelpers` 类似但 `interpretChildren` 返回 `AsyncIterable` | [异步解释 API](zh-CN-Async-Interpret#asyncinterprethelpers) |
| `AsyncUnhandledStrategy<TNode, TEnv>` | 和 `UnhandledStrategy` 类似但回调可返回 `Awaitable` | [异步解释 API](zh-CN-Async-Interpret#asyncunhandledstrategy) |
| `AsyncTokenHandler<TNode, TEnv>` | 异步 handler 函数的简写 | [异步解释 API](zh-CN-Async-Interpret#类型参考) |
| `Awaitable<T>` | `T \| Promise<T>`——用于所有异步 API 签名 | [异步解释 API](zh-CN-Async-Interpret#awaitable) |

### 解析器

| 类型 | 是什么 | 详情 |
|------|--------|------|
| `ParserLike` | 任何有 `parse(input, overrides?)` 的对象——`createParser(...)` 满足此接口 | [结构切片](zh-CN-Structural-Slice#parserlike) |
| `ParseOverrides` | `ParserLike.parse` 的选项——`trackPositions`、`baseOffset`、`tracker` | [结构切片](zh-CN-Structural-Slice#parseoverrides) |

### 增量语法糖

| 类型 | 是什么 | 详情 |
|------|--------|------|
| `SliceSession` | 有状态增量 session——`getDocument`、`applyEdit`、`rebuild` | [增量语法糖](zh-CN-Incremental-Sugar#slicesession) |
| `SliceSessionApplyResult` | `applyEdit` 的返回值——`doc`、`mode`、`fallbackReason?` | [增量语法糖](zh-CN-Incremental-Sugar#slicesessionapplyresult) |

### 结构查询

| 类型 | 是什么 | 详情 |
|------|--------|------|
| `StructuralTagNode` | `Extract<StructuralNode, { type: "inline" \| "raw" \| "block" }>`——收窄后的标签节点 | [结构查询](zh-CN-Structural-Query#类型参考) |
| `StructuralVisitContext` | `{ parent, depth, index }`——predicate 和 visitor 的上下文 | [结构查询](zh-CN-Structural-Query#structuralvisitcontext) |
| `StructuralPredicate` | `(node, ctx) => boolean`——`findFirst` / `findAll` 的谓词 | [结构查询](zh-CN-Structural-Query#类型参考) |
| `StructuralVisitor` | `(node, ctx) => void`——`walkStructural` 的访问者 | [结构查询](zh-CN-Structural-Query#类型参考) |

### Lint

| 类型 | 是什么 | 详情 |
|------|--------|------|
| `LintRule` | 规则接口——`id`、`severity?`、`check(ctx)` | [Lint](zh-CN-Lint#lintrule) |
| `LintContext` | `check` 中的上下文——`source`、`tree`、`report`、`findFirst`、`findAll`、`walk` | [Lint](zh-CN-Lint#lintcontext) |
| `LintOptions` | `lintStructural` 的选项——`rules`、`overrides?`、`parseOptions?`、`onRuleError?`、`failFast?` | [Lint](zh-CN-Lint#lintoptions) |
| `Diagnostic` | 诊断结果——`ruleId`、`severity`、`message`、`span`、`node?`、`fix?` | [Lint](zh-CN-Lint#diagnostic) |
| `DiagnosticSeverity` | `"error" \| "warning" \| "info" \| "hint"` | [Lint](zh-CN-Lint#diagnosticseverity) |
| `Fix` | 自动修复——`description`、`edits: TextEdit[]` | [Lint](zh-CN-Lint#fix--textedit) |
| `TextEdit` | 源码编辑——`span: SourceSpan`、`newText: string` | [Lint](zh-CN-Lint#fix--textedit) |
| `ReportInfo` | `ctx.report()` 的参数——`Diagnostic` 去掉 `ruleId`，severity 可选 | [Lint](zh-CN-Lint#reportinfo) |
