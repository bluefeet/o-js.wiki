```javascript
var Person = new o.Constructor({
    attributes: {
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

`o.Constructor` is a thin wrapper around a `o.Trait` and accepts all the same arguments.  The underlying trait of the constructor is installed on the constructor's prototype so that any objects created with the constructor have the trait automatically applied.

See the [o.Trait](o.Trait) documentation for documentation on what arguments this accepts.