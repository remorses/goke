---
'goke': minor
---

Add `UserError` for expected failures thrown by a command action. goke prints only `error: <message>` and exits 1: no stack trace, and no `Run "mycli <command> --help" for usage information.` hint, because the usage was right.

```ts
import { goke, UserError } from 'goke'

cli.command('release', 'End the lease').action(async () => {
  const response = await fetch(url, { method: 'DELETE' })
  if (!response.ok) throw new UserError(`lease 42 is not active`)
})
```

```
$ mycli release
error: lease 42 is not active
```

Other thrown errors still print their stack, and usage errors (`GokeError`) still print the help hint.

Fixes #7
