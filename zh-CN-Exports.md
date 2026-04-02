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
| `enclosingNode` | 函数 | 按偏移量定位最深标签节点 | [结构查询](zh-CN-Structural-Query#enclosingnode最深标签定位) |

## Lint

| 导出 | 类别 | 说明 | 详情 |
|------|------|------|------|
| `lintStructural` | 函数 | 运行规则，返回排序后的诊断 | [Lint](zh-CN-Lint#lintstructural-工作流程) |
| `applyLintFixes` | 函数 | 原子化应用可修复的诊断 | [Lint](zh-CN-Lint#applylintfixes-工作原理) |

## 结构切片

| 导出 | 类别 | 说明 | 详情 |
|------|------|------|------|
| `parseSlice` | 函数 | 局部重解析 + 位置映射 | [结构切片](zh-CN-Structural-Slice) |

## 异步

| 导出 | 类别 | 说明 | 详情 |
|------|------|------|------|
| `interpretTextAsync` | 函数 | 异步解析 + 解释 | [解释 API](zh-CN-Interpret#异步-api) |
| `interpretTokensAsync` | 函数 | 异步 token 树遍历 | [解释 API](zh-CN-Interpret#异步-api) |
| `fromAsyncHandlerMap` | 辅助 | `fromHandlerMap` 的异步版 | [解释 API](zh-CN-Interpret#异步-api) |
| `wrapAsyncHandlers` | 辅助 | `wrapHandlers` 的异步版 | [解释 API](zh-CN-Interpret#异步-api) |
| `collectNodesAsync` | 辅助 | 收集 `AsyncIterable` 为数组 | [解释 API](zh-CN-Interpret#异步-api) |

## 类型

`InterpretRuleset`, `InterpretResult`, `ResolvedResult`, `InterpretHelpers`, `UnhandledStrategy`, `TokenHandler`, `TextResult`, `ParserLike`, `ParseOverrides`, `StructuralTagNode`, `StructuralVisitContext`, `StructuralPredicate`, `StructuralVisitor`, `LintRule`, `LintContext`, `LintOptions`, `Diagnostic`, `DiagnosticSeverity`, `Fix`, `TextEdit`, `ReportInfo`, `AsyncInterpretRuleset`, `AsyncInterpretResult`, `AsyncResolvedResult`, `AsyncInterpretHelpers`, `AsyncUnhandledStrategy`, `AsyncTokenHandler`, `Awaitable`
