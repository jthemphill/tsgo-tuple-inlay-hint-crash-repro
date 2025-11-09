* Reproduces https://github.com/microsoft/typescript-go/issues/2039

To use:

1. Load this repo in a fresh VSCode profile
2. Install the recommended VSCode extension (The tsgo VSCode extension known as "TypeScriptTeam.native-preview")
3. Make sure that the setting `"typescript.inlayHints.parameterTypes.enabled": true` is enabled
4. Open `index.ts`. You should see an error pop up. The error should look like this:

```
[Error - 8:25:57 PM] Request textDocument/inlayHint failed.
  Message: InternalError: panic handling request textDocument/inlayHint: Unhandled case in Node.ElementList: KindTupleType
  Code: -32603 
panic handling request textDocument/inlayHint Unhandled case in Node.ElementList: KindTupleType goroutine 43 [running]:
runtime/debug.Stack()
	runtime/debug/stack.go:26 +0x64
github.com/microsoft/typescript-go/internal/lsp.(*Server).recover(0x14000000f00, 0x14002073050)
	github.com/microsoft/typescript-go/internal/lsp/server.go:571 +0x44
panic({0x100844b60?, 0x14000402d80?})
	runtime/panic.go:783 +0x120
github.com/microsoft/typescript-go/internal/ast.(*Node).ElementList(0x0?)
	github.com/microsoft/typescript-go/internal/ast/ast.go:1073 +0xf8
github.com/microsoft/typescript-go/internal/ast.(*Node).Elements(...)
	github.com/microsoft/typescript-go/internal/ast/ast.go:1077
github.com/microsoft/typescript-go/internal/ls.(*inlayHintState).getInlayHintLabelParts.func1(0x1400192a080)
	github.com/microsoft/typescript-go/internal/ls/inlay_hints.go:524 +0x4524
github.com/microsoft/typescript-go/internal/ls.(*inlayHintState).getInlayHintLabelParts(0x140007949e8?, 0x14001702380?)
	github.com/microsoft/typescript-go/internal/ls/inlay_hints.go:745 +0x90
github.com/microsoft/typescript-go/internal/ls.(*inlayHintState).typeToInlayHintParts(0x140006903c0, 0x10059584c?)
	github.com/microsoft/typescript-go/internal/ls/inlay_hints.go:313 +0x50
github.com/microsoft/typescript-go/internal/ls.(*inlayHintState).getParameterDeclarationTypeHints(0x140006903c0, 0x1008b7c00?)
	github.com/microsoft/typescript-go/internal/ls/inlay_hints.go:304 +0x84
github.com/microsoft/typescript-go/internal/ls.(*inlayHintState).addParameterTypeHint(0x140006903c0, 0x140002353b0, 0x14000783c70)
	github.com/microsoft/typescript-go/internal/ls/inlay_hints.go:280 +0x50
github.com/microsoft/typescript-go/internal/ls.(*inlayHintState).visitFunctionLikeForParameterType(0x140006903c0, 0x14001ffc780)
	github.com/microsoft/typescript-go/internal/ls/inlay_hints.go:266 +0xd8
github.com/microsoft/typescript-go/internal/ls.(*inlayHintState).visit(0x140006903c0, 0x14001ffc780)
	github.com/microsoft/typescript-go/internal/ls/inlay_hints.go:94 +0x2e8
github.com/microsoft/typescript-go/internal/ast.visitNodes(...)
	github.com/microsoft/typescript-go/internal/ast/ast.go:28
github.com/microsoft/typescript-go/internal/ast.visitNodeList(...)
	github.com/microsoft/typescript-go/internal/ast/ast.go:37
github.com/microsoft/typescript-go/internal/ast.(*CallExpression).ForEachChild(0x140001273f0, 0x14000402cf0)
	github.com/microsoft/typescript-go/internal/ast/ast.go:6849 +0x114
github.com/microsoft/typescript-go/internal/ast.(*Node).ForEachChild(...)
	github.com/microsoft/typescript-go/internal/ast/ast.go:242
github.com/microsoft/typescript-go/internal/ls.(*inlayHintState).visit(0x140006903c0, 0x140001273f0)
	github.com/microsoft/typescript-go/internal/ls/inlay_hints.go:101 +0x390
github.com/microsoft/typescript-go/internal/ast.visit(...)
	github.com/microsoft/typescript-go/internal/ast/ast.go:21
github.com/microsoft/typescript-go/internal/ast.(*ExpressionStatement).ForEachChild(0x14000071008?, 0x14000402cd0?)
	github.com/microsoft/typescript-go/internal/ast/ast.go:3637 +0x34
github.com/microsoft/typescript-go/internal/ast.(*Node).ForEachChild(...)
	github.com/microsoft/typescript-go/internal/ast/ast.go:242
github.com/microsoft/typescript-go/internal/ls.(*inlayHintState).visit(0x140006903c0, 0x140006b1200)
	github.com/microsoft/typescript-go/internal/ls/inlay_hints.go:101 +0x390
github.com/microsoft/typescript-go/internal/ast.visitNodes(...)
	github.com/microsoft/typescript-go/internal/ast/ast.go:28
github.com/microsoft/typescript-go/internal/ast.visitNodeList(...)
	github.com/microsoft/typescript-go/internal/ast/ast.go:37
github.com/microsoft/typescript-go/internal/ast.(*Block).ForEachChild(0x14000235340?, 0x14000402cd0)
	github.com/microsoft/typescript-go/internal/ast/ast.go:3681 +0x74
github.com/microsoft/typescript-go/internal/ast.(*Node).ForEachChild(...)
	github.com/microsoft/typescript-go/internal/ast/ast.go:242
github.com/microsoft/typescript-go/internal/ls.(*inlayHintState).visit(0x140006903c0, 0x140006ba360)
	github.com/microsoft/typescript-go/internal/ls/inlay_hints.go:101 +0x390
github.com/microsoft/typescript-go/internal/ast.visit(...)
	github.com/microsoft/typescript-go/internal/ast/ast.go:21
github.com/microsoft/typescript-go/internal/ast.(*FunctionDeclaration).ForEachChild(0x1400023f8c0, 0x14000402c90)
	github.com/microsoft/typescript-go/internal/ast/ast.go:4106 +0x1a0
github.com/microsoft/typescript-go/internal/ast.(*Node).ForEachChild(...)
	github.com/microsoft/typescript-go/internal/ast/ast.go:242
github.com/microsoft/typescript-go/internal/ls.(*inlayHintState).visit(0x140006903c0, 0x1400023f8c0)
	github.com/microsoft/typescript-go/internal/ls/inlay_hints.go:101 +0x390
github.com/microsoft/typescript-go/internal/ast.visitNodes(...)
	github.com/microsoft/typescript-go/internal/ast/ast.go:28
github.com/microsoft/typescript-go/internal/ast.visitNodeList(...)
	github.com/microsoft/typescript-go/internal/ast/ast.go:37
github.com/microsoft/typescript-go/internal/ast.(*SourceFile).ForEachChild(0x14000242f08, 0x14000402c80)
	github.com/microsoft/typescript-go/internal/ast/ast.go:10862 +0xa4
github.com/microsoft/typescript-go/internal/ast.(*Node).ForEachChild(...)
	github.com/microsoft/typescript-go/internal/ast/ast.go:242
github.com/microsoft/typescript-go/internal/ls.(*inlayHintState).visit(0x140006903c0, 0x14000242f08)
	github.com/microsoft/typescript-go/internal/ls/inlay_hints.go:101 +0x390
github.com/microsoft/typescript-go/internal/ls.(*LanguageService).ProvideInlayHint(0x14001906fc0, {0x100a67320, 0x140006a0640}, 0x14002073020)
	github.com/microsoft/typescript-go/internal/ls/inlay_hints.go:45 +0x1cc
github.com/microsoft/typescript-go/internal/lsp.(*Server).handleInlayHint(0x1400017f560?, {0x100a67320?, 0x140006a0640?}, 0x14000218500?, 0x40?)
	github.com/microsoft/typescript-go/internal/lsp/server.go:986 +0x2c
github.com/microsoft/typescript-go/internal/lsp.init.func1.registerLanguageServiceDocumentRequestHandler[...].27({0x100a67320, 0x140006a0640}, 0x14002073050)
	github.com/microsoft/typescript-go/internal/lsp/server.go:557 +0xe0
github.com/microsoft/typescript-go/internal/lsp.(*Server).handleRequestOrNotification(0x14000000f00, {0x100a67320, 0x140006a0640}, 0x14002073050)
	github.com/microsoft/typescript-go/internal/lsp/server.go:451 +0xf4
github.com/microsoft/typescript-go/internal/lsp.(*Server).dispatchLoop.func1()
	github.com/microsoft/typescript-go/internal/lsp/server.go:356 +0x34
created by github.com/microsoft/typescript-go/internal/lsp.(*Server).dispatchLoop in goroutine 18
	github.com/microsoft/typescript-go/internal/lsp/server.go:376 +0x79c

[Error - 8:25:58 PM] Request textDocument/inlayHint failed.
  Message: InternalError: panic handling request textDocument/inlayHint: Unhandled case in Node.ElementList: KindTupleType
  Code: -32603 
```