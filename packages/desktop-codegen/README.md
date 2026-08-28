# @croco/desktop-codegen

Deterministic generators for Croco desktop contract artifacts.

## Renderer clients

`generateDesktopRendererClients(graph)` emits one browser-safe TypeScript client for each local window profile and
no client for remote windows. Generated clients expose only contract methods and payload-only event subscriptions:

```typescript
import { desktop } from "./generated/desktop";

const result = await desktop.project.readFile({ path: "README.md" }, { signal });
const unsubscribe = desktop.project.fileChanged.subscribe((payload) => {
  console.log(payload.path);
});
```

Command IDs, event IDs, bridge namespaces, response generics, and timeout controls remain private to generated code.
Callers may pass only an `AbortSignal`; the contract's execution timeout cannot be replaced or extended. Input,
output, grant-reference, Problem-union, and event-payload types are derived from the deterministic
`DesktopContractGraph` rather than caller-selected generics.

Generation fails when the graph has diagnostics, duplicate or missing records, inconsistent member IDs, unresolved
Problems or grants, or missing schema descriptors. Output ordering is independent of declaration order.
