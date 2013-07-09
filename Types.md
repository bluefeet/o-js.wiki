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

```javascript
var Person = new o.Constructor({
    attributes: {
        age: { type: o.integerType }
    }
});
```

# Constructors

## EqualType

## AnyType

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
