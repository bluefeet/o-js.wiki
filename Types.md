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

    <type> = new o.AllType( <typesArray>, [<arguments>] );

Similar to `o.AnyType`, this type constructor verifies that the passed in value passes every single one of the types in `<typesArray>`.

## NoneType

    <type> = new o.NoneType( <typesArray>, [<arguments>] );

This is the opposite of `o.AllType` in that value must not pass any of the types in `<typesArray>`.

## NotType

    <type> = new o.NotType( <type>, [<arguments>] );

```js
var notNullType = new o.NotType( o.nullType );
var foo = null;
if (!notNullType.check(null)) console.log('null is not not null');
if (notNullType.check(1)) console.log('1 is not null');
```

This inverts the given `<type>`'s validation, causing it to return `true` if it would have returned `false`, and `false` if it would have returned `true`.

## EnumType

    <type> = new o.EnumType( <valuesArray>, [<arguments>] );

```js
var rgbType = new o.EnumType( ['red', 'green', 'blue'] );
if (rgbType.check('red')) console.log('red is in rgb');
if (!rgbType.check('purple')) console.log('purple is not rgb');
```

Creates an enum type where the value must strictly match one of the
values in `<valuesArray>`.

## TypeOfType

    <type> = new o.TypeOfType( <typeofString>, [<arguments>] );

```js
var stringType = new o.TypeOfType( 'string' );
if (stringType.check('foo')) console.log('string primitive is typeof string');
if (!stringType.check(new String('foo'))) console.log('string object is not typeof string')
```

Creates a type that validates that the value is `typeof` `<typeofString>`.  This is actually how all the pre-defined primitive types are created, such as `o.booleanPrimitiveType` and `o.numberPrimitiveType`.

## InstanceOfType

    <type> = new o.InstanceOfType( <constructor>, [<arguments>] );

```js
var Dog = function (name) { this.name=name };
var Cat = function (name) { this.name=name };
var fido = new Dog('Fido');
var whiskers = new Cat('Whiskers');
var isDogType = new o.instanceOfType( Dog );
if (isDogType.check(fido)) console.log('fido is a dog');
if (!isDogType.checl(whiskers)) console.log('whiskers is not a dog');
```

Creates a type that validates that the value is an `instanceof` the `<constructor>` function.  Many of the pre-defined types are created using this, such as `o.stringObjectType` and `o.arrayType`.

## DuckType

## ArrayOfType

## ObjectOfType

## PatternType

```javascript
var nameType = new o.PatternType(/^[A-Z][a-z]+$/);
```
