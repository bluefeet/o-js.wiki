Documentation of the o.js JavaScript library.

## Constructor

```javascript
var Person = new o.Constructor({
    has: {
        firstName: { type:o.nonEmptyStringType, required:true },
        lastName: { type:o.nonEmptyStringType, required:true },
        age: { type:new o.AllType([ o.positiveType, o.integerType ]), required:true }
    }
});

var bilbo = new Person({
    firstName: 'Bilbo',
    lastName: 'Baggins',
    age: 111
});
```