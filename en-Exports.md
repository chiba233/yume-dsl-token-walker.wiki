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
| `nodePathAtOffset` | function | Full path from root to deepest node at offset | [Structural Query](en-Structural-Query#nodepathatoffset--full-path-to-deepest-node) |
| `enclosingNode` | function | Deepest tag node at source offset | [Structural Query](en-Structural-Query#enclosingnode--deepest-tag-at-position) |

## Lint

| Export | Kind | Description | Details |
|--------|------|-------------|---------|
| `lintStructural` | function | Run rules, return sorted diagnostics | [Lint](en-Lint#how-lintstructural-works) |
| `applyLintFixes` | function | Apply fixable diagnostics atomically | [Lint](en-Lint#how-applylintfixes-works) |

## Structural Slice

| Export | Kind | Description | Details |
|--------|------|-------------|---------|
| `parseSlice` | function | Re-parse a region with position mapping (optional `fullTree` for shorthand fallback optimization) | [Structural Slice](en-Structural-Slice) |

## Incremental Sugar

| Export | Kind | Description | Details |
|--------|------|-------------|---------|
| `toSliceEdit` | function | Convert `SourceSpan` to `IncrementalEdit` | [Incremental Sugar](en-Incremental-Sugar#tosliceeditspan-newtext) |
| `replaceSliceText` | function | Pure string replace by span offsets | [Incremental Sugar](en-Incremental-Sugar#replaceslicetextsource-span-newtext) |
| `createSliceSession` | function | Create an incremental session | [Incremental Sugar](en-Incremental-Sugar#createslicesessionsource-options-sessionoptions) |
| `applyIncrementalEditBySpan` | function | Apply span edit to session | [Incremental Sugar](en-Incremental-Sugar#applyincrementaleditbyspansession-span-newtext-options) |


## Asynchronous

| Export | Kind | Description | Details |
|--------|------|-------------|---------|
| `interpretTextAsync` | function | Async parse + interpret | [Async Interpret](en-Async-Interpret) |
| `interpretTokensAsync` | function | Async token tree walk | [Async Interpret](en-Async-Interpret) |
| `fromAsyncHandlerMap` | helper | Async version of `fromHandlerMap` | [Async Interpret](en-Async-Interpret#async-helpers) |
| `wrapAsyncHandlers` | helper | Async version of `wrapHandlers` | [Async Interpret](en-Async-Interpret#async-helpers) |
| `collectNodesAsync` | helper | Collect `AsyncIterable` to array | [Async Interpret](en-Async-Interpret#async-helpers) |

## Types

### Interpret (sync)

| Type | What it is | Details |
|------|-----------|---------|
| `InterpretRuleset<TNode, TEnv>` | The ruleset you pass to `interpretTokens` — `createText`, `interpret`, `onUnhandled?`, `onError?` | [Interpret](en-Interpret#interpretruleset) |
| `InterpretResult<TNode>` | Return type of `interpret` — 5 variants: `nodes`, `text`, `flatten`, `unhandled`, `drop` | [Interpret](en-Interpret#your-interpret-function-returns-what) |
| `ResolvedResult<TNode>` | `InterpretResult` minus `unhandled` — return type for `onUnhandled` strategy functions | [Interpret](en-Interpret#interpretruleset) |
| `InterpretHelpers<TNode, TEnv>` | Object passed to `interpret` — `interpretChildren`, `flattenText`, `env` | [Interpret](en-Interpret#interprethelpers) |
| `UnhandledStrategy<TNode, TEnv>` | `"throw" \| "flatten" \| "drop" \| function` — what to do with unhandled tokens | [Interpret](en-Interpret#onunhandled-strategy) |
| `TokenHandler<TNode, TEnv>` | Shorthand for a single sync handler function: `(token, helpers) => ResolvedResult` | [Interpret](en-Interpret#helper-quick-reference) |
| `TextResult` | `{ type: "text"; text: string }` — return type of `debugUnhandled`'s callback | [Interpret](en-Interpret#helper-quick-reference) |

### Interpret (async)

| Type | What it is | Details |
|------|-----------|---------|
| `AsyncInterpretRuleset<TNode, TEnv>` | Async version of `InterpretRuleset` — `interpret` can return `Promise` | [Async Interpret](en-Async-Interpret#asyncinterpretruleset) |
| `AsyncInterpretResult<TNode>` | Like `InterpretResult` but `nodes` can be `AsyncIterable` | [Async Interpret](en-Async-Interpret#asyncinterpretresult) |
| `AsyncResolvedResult<TNode>` | `AsyncInterpretResult` minus `unhandled` | [Async Interpret](en-Async-Interpret#type-reference) |
| `AsyncInterpretHelpers<TNode, TEnv>` | Like `InterpretHelpers` but `interpretChildren` returns `AsyncIterable` | [Async Interpret](en-Async-Interpret#asyncinterprethelpers) |
| `AsyncUnhandledStrategy<TNode, TEnv>` | Like `UnhandledStrategy` but callback can return `Awaitable` | [Async Interpret](en-Async-Interpret#asyncunhandledstrategy) |
| `AsyncTokenHandler<TNode, TEnv>` | Shorthand for an async handler function | [Async Interpret](en-Async-Interpret#type-reference) |
| `Awaitable<T>` | `T \| Promise<T>` — used throughout async API signatures | [Async Interpret](en-Async-Interpret#awaitable) |

### Parser

| Type | What it is | Details |
|------|-----------|---------|
| `ParserLike` | Any object with `parse(input, overrides?)` — `createParser(...)` satisfies this | [Structural Slice](en-Structural-Slice#parserlike) |
| `ParseOverrides` | Options for `ParserLike.parse` — `trackPositions`, `baseOffset`, `tracker` | [Structural Slice](en-Structural-Slice#parseoverrides) |

### Incremental Sugar

| Type | What it is | Details |
|------|-----------|---------|
| `SliceSession` | Stateful incremental session — `getDocument`, `applyEdit`, `rebuild` | [Incremental Sugar](en-Incremental-Sugar#slicesession) |
| `SliceSessionApplyResult` | Result of `applyEdit` — `doc`, `mode`, `fallbackReason?` | [Incremental Sugar](en-Incremental-Sugar#slicesessionapplyresult) |

### Structural Query

| Type | What it is | Details |
|------|-----------|---------|
| `StructuralTagNode` | `Extract<StructuralNode, { type: "inline" \| "raw" \| "block" }>` — narrowed tag node | [Structural Query](en-Structural-Query#type-reference) |
| `StructuralVisitContext` | `{ parent, depth, index }` — context for predicates and visitors | [Structural Query](en-Structural-Query#structuralvisitcontext) |
| `StructuralPredicate` | `(node, ctx) => boolean` — predicate for `findFirst` / `findAll` | [Structural Query](en-Structural-Query#type-reference) |
| `StructuralVisitor` | `(node, ctx) => void` — visitor for `walkStructural` | [Structural Query](en-Structural-Query#type-reference) |

### Lint

| Type | What it is | Details |
|------|-----------|---------|
| `LintRule` | Rule interface — `id`, `severity?`, `check(ctx)` | [Lint](en-Lint#lintrule) |
| `LintContext` | Context in `check` — `source`, `tree`, `report`, `findFirst`, `findAll`, `walk` | [Lint](en-Lint#lintcontext) |
| `LintOptions` | Options for `lintStructural` — `rules`, `overrides?`, `parseOptions?`, `onRuleError?`, `failFast?` | [Lint](en-Lint#lintoptions) |
| `Diagnostic` | Lint result — `ruleId`, `severity`, `message`, `span`, `node?`, `fix?` | [Lint](en-Lint#diagnostic) |
| `DiagnosticSeverity` | `"error" \| "warning" \| "info" \| "hint"` | [Lint](en-Lint#diagnosticseverity) |
| `Fix` | Auto-fix — `description`, `edits: TextEdit[]` | [Lint](en-Lint#fix--textedit) |
| `TextEdit` | Source edit — `span: SourceSpan`, `newText: string` | [Lint](en-Lint#fix--textedit) |
| `ReportInfo` | Argument to `ctx.report()` — `Diagnostic` minus `ruleId`, severity optional | [Lint](en-Lint#reportinfo) |
