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

`o.Constructor` creates a function constructor object which is a thin wrapper around a `o.Trait`.  When an object is created the underlying trait is installed on the object and the object is returned.  See the [o.Trait](wiki/o.Trait) documentation for more documentation of what arguments this accepts.