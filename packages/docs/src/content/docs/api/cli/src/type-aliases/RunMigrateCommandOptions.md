---
editUrl: false
next: false
prev: false
title: "RunMigrateCommandOptions"
---

> **RunMigrateCommandOptions** = `object`

## Properties

### cwd?

> `readonly` `optional` **cwd?**: `string`

---

### env?

> `readonly` `optional` **env?**: `Readonly`\<`Record`\<`string`, `string` \| `undefined`\>\>

---

### resolveBin?

> `readonly` `optional` **resolveBin?**: () => `string`

#### Returns

`string`

---

### spawn?

> `readonly` `optional` **spawn?**: [`MigrationRunnerSpawn`](/api/cli/src/type-aliases/migrationrunnerspawn/)

---

### stderr?

> `readonly` `optional` **stderr?**: (`message`) => `void`

#### Parameters

##### message

`string`

#### Returns

`void`

---

### stdout?

> `readonly` `optional` **stdout?**: (`message`) => `void`

#### Parameters

##### message

`string`

#### Returns

`void`
