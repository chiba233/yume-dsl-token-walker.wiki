# Exports

[Home](Home) | [Interpret](en-Interpret)

Complete export reference. For detailed documentation, follow the links to individual wiki pages.

## Synchronous

| Export | Kind | Description | Details |
|--------|------|-------------|---------|
| `interpretText` | function | Parse DSL text + interpret in one call | [Interpret](en-Interpret#30-second-quick-start) |
| `interpretTokens` | function | Walk a token tree and yield output nodes | [Interpret](en-Interpret#complete-signature-reference) |
| `flattenText` | function | Extract plain text from a token value | [Interpret](en-Interpret#demo-3-plain-text-output-search-index--preview) |
| `createRuleset` | helper | Identity function for type inference | [Interpret](en-Interpret#helper-quick-reference) |
| `fromHandlerMap` | helper | Build `interpret` from a handler record | [Interpret](en-Interpret#helper-quick-reference) |
| `dropToken` | helper | Handler that emits nothing | [Interpret](en-Interpret#helper-quick-reference) |
| `unwrapChildren` | helper | Handler that passes through children | [Interpret](en-Interpret#helper-quick-reference) |
| `wrapHandlers` | helper | Wrap every handler with shared logic | [Interpret](en-Interpret#helper-quick-reference) |
| `debugUnhandled` | helper | Render unhandled tokens as placeholders | [Interpret](en-Interpret#onunhandled-strategy) |
| `collectNodes` | helper | `Array.from` sugar for generators | [Interpret](en-Interpret#helper-quick-reference) |

## Structural Query

| Export | Kind | Description | Details |
|--------|------|-------------|---------|
| `findFirst` | function | DFS — first matching node | [Structural Query](en-Structural-Query#findfirst--first-match) |
| `findAll` | function | DFS — all matching nodes | [Structural Query](en-Structural-Query#findall--all-matches) |
| `walkStructural` | function | DFS — visit every node with context | [Structural Query](en-Structural-Query#walkstructural--visit-every-node) |
| `nodeAtOffset` | function | Deepest node at source offset | [Structural Query](en-Structural-Query#nodeatoffset--deepest-node-at-position) |
| `enclosingNode` | function | Deepest tag node at source offset | [Structural Query](en-Structural-Query#enclosingnode--deepest-tag-at-position) |

## Lint

| Export | Kind | Description | Details |
|--------|------|-------------|---------|
| `lintStructural` | function | Run rules, return sorted diagnostics | [Lint](en-Lint#how-lintstructural-works) |
| `applyLintFixes` | function | Apply fixable diagnostics atomically | [Lint](en-Lint#how-applylintfixes-works) |

## Structural Slice

| Export | Kind | Description | Details |
|--------|------|-------------|---------|
| `parseSlice` | function | Re-parse a region with position mapping | [Structural Slice](en-Structural-Slice) |

## Asynchronous

| Export | Kind | Description | Details |
|--------|------|-------------|---------|
| `interpretTextAsync` | function | Async parse + interpret | [Interpret](en-Interpret#async-api) |
| `interpretTokensAsync` | function | Async token tree walk | [Interpret](en-Interpret#async-api) |
| `fromAsyncHandlerMap` | helper | Async version of `fromHandlerMap` | [Interpret](en-Interpret#async-api) |
| `wrapAsyncHandlers` | helper | Async version of `wrapHandlers` | [Interpret](en-Interpret#async-api) |
| `collectNodesAsync` | helper | Collect `AsyncIterable` to array | [Interpret](en-Interpret#async-api) |

## Types

`InterpretRuleset`, `InterpretResult`, `ResolvedResult`, `InterpretHelpers`, `UnhandledStrategy`, `TokenHandler`, `TextResult`, `ParserLike`, `ParseOverrides`, `StructuralTagNode`, `StructuralVisitContext`, `StructuralPredicate`, `StructuralVisitor`, `LintRule`, `LintContext`, `LintOptions`, `Diagnostic`, `DiagnosticSeverity`, `Fix`, `TextEdit`, `ReportInfo`, `AsyncInterpretRuleset`, `AsyncInterpretResult`, `AsyncResolvedResult`, `AsyncInterpretHelpers`, `AsyncUnhandledStrategy`, `AsyncTokenHandler`, `Awaitable`
