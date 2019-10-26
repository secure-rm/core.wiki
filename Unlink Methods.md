# Log

**`log ()`**

- Help to construct the tree of erased files.
- No arguments.
- Used in `preview` standard.

# Then

**`then (fun)`**

- Your custom function to apply on the file.
- `fun` [\<Function\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) :
  - `(file: string, fileSize: number, uuid: string) => Promise<{ file: string, fileSize: number }>`

```javascript
// TODO: example
```

# Random

**`random (passes)`**

- Write cryptographically strong pseudo-random data.
- `passes` [\<Number\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Number_type) :
  - the number of times the function is executed.
  - Default: `1`

# Zeroes

**`zeroes (passes)`**

- Write zeroes on the whole file.
- `passes` [\<Number\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Number_type) :
  - the number of times the function is executed.
  - Default: `1`

# Ones

**`ones (passes)`**

- Write ones on the whole file.
- `passes` [\<Number\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Number_type) :
  - the number of times the function is executed.
  - Default: `1`


# Byte

**`byte (data, passes)`**

- Write one byte on the whole file.
- `data` [\<Number\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Number_type) :
  - A byte: must be between `0x00` and `0xFF` (Hexadecimal)
- `passes` [\<Number\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Number_type) :
  - the number of times the function is executed.
  - Default: `1`

```javascript
// TODO: example
```

# byteArray

**`byteArray (dataArray: number[], passes: number = 1)`**

- Write an array of bytes on the whole file.
- `dataArray` [Array\<number\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Number_type) :
  - The array containing the bytes.
- `passes` [\<Number\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Number_type) :
  - the number of times the function is executed.
  - Default: `1`

```javascript
// TODO: example
```

# forByte

**`forByte (options)`**

- A `for` loop, write the value of the variable at each iteration.
- `options` [\<Object\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) :
  - `init` [\<Number\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Number_type) : initialize the counter variable.
  - `condition` [\<Function\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) : An expression to be evaluated before each loop iteration.
    - `(i: number) => Boolean`
  - `increment` [\<Function\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) : The increment of the counter variable after each loop iteration.
    - `(i: number) => number`

```javascript
// TODO: example
```

# RandomByte

**`random (passes)`**

- Write one cryptographically strong pseudo-random byte on the whole file.
- `passes` [\<Number\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Number_type) :
  - the number of times the function is executed.
  - Default: `1`

# Complementary

**`complementary ()`**

- Write the binary complement of the file.
- No arguments.

# Complementary

**`rename ()`**

- Rename the file to a random string of length `12`.
- No arguments.
- 
# Truncate

**`truncate ()`**

- Truncate to between 25% and 75% of the file size.
- No arguments.

# Unlink

**`unlink ()`**

- The last function to be executed: unlink the file pointer.
- Required, invalid standard if omitted.
- No arguments.

# Compile (Technical)

**`compile`**

- Use this if you want to compile the standard without unlink.
- Useful for preview and testing uses.
- Used in `unlink()`.