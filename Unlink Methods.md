The `Unlink` object helps you create your own custom unlink method.

Invoke it and chain the methods:
```javascript
new srm.Unlink()
  .random()
  .unlink()
```
Unless you know what you're doing, always end with `.unlink()`.

## Summary <!-- omit in toc -->
- [Log](#log)
- [Then](#then)
- [Random](#random)
- [Zeroes](#zeroes)
- [Ones](#ones)
- [Byte](#byte)
- [byteArray](#bytearray)
- [forByte](#forbyte)
- [RandomByte](#randombyte)
- [Complementary](#complementary)
- [Rename](#rename)
- [Truncate](#truncate)
- [Unlink](#unlink)
- [Compile (Technical)](#compile-technical)

## Log

**`log ()`**

- Help to construct the tree of erased files.
- No arguments.
- Used in `preview` standard.

## Then

**`then (fun)`**

- Your custom function to apply on the file.
- `fun` [\<Function\>] :
  - `(file: string, fileSize: number, uuid: string) => Promise<{ file: string, fileSize: number }>`

<details>
<summary>Example</summary>

```javascript
new srm.Unlink()
  .then(function (file, fileSize) {
    return new Promise((resolve, reject) => {
      if (file === 'test.js')
        reject(new Error())
      else
        resolve({ file, fileSize })
    })
  })
  .unlink()
```

</details>

## Random

**`random (passes)`**

- Write cryptographically strong pseudo-random data.
- `passes` [\<number\>] :
  - the number of times the function is executed.
  - Default: `1`

## Zeroes

**`zeroes (passes)`**

- Write zeroes on the whole file.
- `passes` [\<number\>] :
  - the number of times the function is executed.
  - Default: `1`

## Ones

**`ones (passes)`**

- Write ones on the whole file.
- `passes` [\<number\>] :
  - the number of times the function is executed.
  - Default: `1`


## Byte

**`byte (data, passes)`**

- Write one byte on the whole file.
- `data` [\<number\>] :
  - A byte: must be between `0x00` and `0xFF` (Hexadecimal)
- `passes` [\<number\>] :
  - the number of times the function is executed.
  - Default: `1`

<details>
<summary>Example</summary>

```javascript
new Unlink()
  .byte(0x55)
  .unlink()
```

</details>


## byteArray

**`byteArray (dataArray: number[], passes: number = 1)`**

- Write an array of bytes on the whole file.
- `dataArray` [Array\<number\>] :
  - The array containing the bytes.
- `passes` [\<number\>] :
  - the number of times the function is executed.
  - Default: `1`

<details>
<summary>Example</summary>

```javascript
new Unlink()
  .byteArray([0x92, 0x49, 0x24])
  .unlink()
```

</details>

## forByte

**`forByte (options)`**

- A `for` loop, write the value of the variable at each iteration.
- `options` [\<Object\>] :
  - `init` [\<number\>] : initialize the counter variable.
  - `condition` [\<Function\>] : An expression to be evaluated before each loop iteration.
    - `(i: number) => boolean`
  - `increment` [\<Function\>] : The increment of the counter variable after each loop iteration.
    - `(i: number) => number`

<details>
<summary>Example</summary>

```javascript
new Unlink()
  .forByte({
    init: 0x00,
    condition: i => i < 0xFF,
    increment: i => i + 0x11
  })
  .unlink()
```

</details>

## RandomByte

**`random (passes)`**

- Write one cryptographically strong pseudo-random byte on the whole file.
- `passes` [\<number\>] :
  - the number of times the function is executed.
  - Default: `1`

## Complementary

**`complementary ()`**

- Write the binary complement of the file.
- No arguments.

## Rename

**`rename ()`**

- Rename the file to a random string of length `12`.
- No arguments.
- 
## Truncate

**`truncate ()`**

- Truncate to between 25% and 75% of the file size.
- No arguments.

## Unlink

**`unlink ()`**

- The last function to be executed: unlink the file pointer.
- Required, invalid standard if omitted.
- No arguments.

## Compile (Technical)

**`compile`**

- Use this if you want to compile the standard without unlink.
- Useful for preview and testing uses.
- Used in `unlink()`.


[\<Object\>]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object
[\<Class\>]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/class
[\<Function\>]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function
[\<Error\>]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error
[\<string\>]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#String_type
[\<number\>]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Number_type
[\<boolean\>]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Boolean_type

[Array\<number\>]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Number_type
