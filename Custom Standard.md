You have the possibility to create your own standard by chaining differents methods.
You can even add your own function with `then`.

Example:
```javascript
const options = {
  customStandard: new srm.Standard({
    unlinkStandard: new srm.Unlink()
      .log()
      .random()
      .then(function (file, fileSize) {
        return new Promise((resolve, reject) => {
          if (file === 'test.js')
            reject(new Error())
          else
            resolve({ file, fileSize })
        })
      })
      .ones()
      .unlink()
    rmdirStandard: new srm.rmdirStandard()
      .log()
      .rmDir()
  })
}

srm('./*', options (err, fileTree) => {
  if (err) throw err
  console.log(`Successfully removed ${fileTree} !`)
})
```

Another possibility is to add your standard to the `srm.standards` object
to retrieve it at any time and add additional properties:

```javascript
srm.standards.myStandardName = new Standard({
  name: 'My Standard Name',
  passes: 3,
  description: 'My standard description!',
  unlinkStandard: new Unlink()
    .log()
    .random()
    .rename()
    .ones()
    .unlink(),
  rmdirStandard: new RmDir()
    .log()
    .rmDir()
})
```

Browse all the functions here: [[Unlink Methods]], [[RmDir Methods]].
