Documentation of the o.js JavaScript library.

<a name="Constructor"></a>
# Constructor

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

This is just a lightweight wrapper around `o.Trait` that returns a constructor rather than an `o.Trait` object.

Since `o.Constructor` is a lightweight wrapper around `o.Trait` and supports the exact same arguments, see the `o.Trait` documentation for details about what arguments it supports.

# Trait

```javascript
var animal = new o.Trait({
    attributes: {
        
    }
});
```

## Arguments

### traits

### attributes

### methods

### around

### before

### after

## Methods

### install

### setFromArgs

# Attribute

## Arguments

### key

### argKey

### valueKey

### devoid

### required

### type

### coerce

### filter

### augments

### chain

### reader

### writer

### predicate

### clearer

### proxies

## Properties

### readerMethod

### writerMethod

### accessorMethod

### predicateMethod

### clearerMethod

### proxyMethods

## Methods

### getValue

### setValue

### hasValue

### clearValue

### setValueFromArgs

### install