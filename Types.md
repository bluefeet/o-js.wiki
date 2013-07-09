# Objects

Many type objects are already defined for all of the built-in JavaScript types.  Below is the list of the types that are currently available.  These type objects are all instances of the [o.Type](o.Type) constructor.

```text
undefined
defined
    null
    boolean
        booleanPrimitive
        booleanObject
    string
        stringPrimitive
        stringObject
        nonEmptyString
    number
        numberPrimitive
        numberObject
        integer
        positive
        negative
        nonZero
    object
        function
        array
        regExp
        date
```

To use these type objects just prefix them with `o.` and suffix them with `Type`, so `integer` becomes `o.integerType`.  For example:

```js
var Person = new o.Constructor({
    attributes: {
        age: { type: o.integerType }
    }
});
```

# Constructors

Type constructors are used to construct complex types that solve common problems.  These constructors all inherit from the [o.Type](o.Type) constructor and support all its arguments and methods.

These constructors all accept two arguments.  The first argument is defined by the individual constructor and is required.  The second argument is optional and, if present, must be an object containing arguments as accepted by [o.Type](o.Type).

## EqualType

    <type> = new o.EqualType( <value>, [<arguments>] )

```js
var greenType = new o.EqualType('green');
if (greenType.check('green')) console.log('green is green');
if (!greenType.check('blue')) console.log('blue is not green');
```

Creates a type that validates that the passed in value passes a strict comparison against the `<value>` argument.

## AnyType

    <type> = new o.AnyType( <typesArray>, [<arguments>] )

```js
var numOrStrType = new o.AnyType([ o.integerType, o.stringType ]);
if (numOrStrType.check(1)) console.log('1 is a num or str');
if (numOrStrType.check('a')) console.log('"a" is a num or str');
if (!numOrStrType.check(null)) console.log('null is not a num or str');
```

This type constructor creates a type that verifies that the passed in value passes at least one of the types in `<typesArray>`.

## AllType

## NoneType

## NotType

## EnumType

## TypeOfType

## InstanceOfType

## DuckType

## ArrayOfType

## ObjectOfType

## PatternType

```javascript
var nameType = new o.PatternType(/^[A-Z][a-z]+$/);
```
