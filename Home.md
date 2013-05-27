Documentation of the o.js JavaScript library.

# Constructor

```javascript
var Person = new o.Constructor({
    has: {
        firstName: { type:o.nonEmptyStringType, required:true },
        lastName: { type:o.nonEmptyStringType, required:true },
        age: { type:new o.AllType([ o.positiveType, o.integerType ]), required:true }
    },
    methods: {
        fullName: function () { return this.firstName() + ' ' + this.lastName() }
    }
});

var bilbo = new Person({
    firstName: 'Bilbo',
    lastName: 'Baggins',
    age: 111
});

console.log( bilbo.fullName() ); // Bilbo Baggins
```