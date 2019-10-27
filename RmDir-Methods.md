The `RmDir` object helps you create your own custom unlink method.

Invoke it and chain the methods:
```javascript
new srm.RmDir()
  .random()
  .rmDir()
```
Unless you know what you're doing, always end with `.rmDir()`.

## Summary <!-- omit in toc -->
- [Log](#log)
- [Then](#then)
- [Rename *(experimental)*](#rename-experimental)
- [RmDir](#rmdir)
- [Compile *(Technical)*](#compile-technical)

## Log

**`log ()`**

- Help to construct the tree of erased directories.
- No arguments.
- Used in `preview` standard.

## Then

**`then (fun)`**

- Your custom function to apply on the directory.
- `fun` [\<Function\>] :
  - `(p: string, uuid: string) => Promise<string>`

<details>
<summary>Example</summary>

```javascript
new srm.Unlink()
  .then(function (p) {
    return new Promise((resolve, reject) => {
      if (p === '/d/code/')
        reject(new Error())
      else
        resolve(p)
    })
  })
  .unlink()
```

</details>

## Rename *(experimental)*

**`rename ()`**

- Rename the directory to a random string of length `12`.
- No arguments.

## RmDir

**`rmDir ()`**

- The last function to be executed: remove the directory.
- Required, invalid standard if omitted.
- No arguments.

## Compile *(Technical)*

**`compile`**

- Use this if you want to compile the standard without rmDir.
- Useful for preview and testing uses.
- Used in `rmDir()`.