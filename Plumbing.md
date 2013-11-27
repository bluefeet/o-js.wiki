# Method Modifiers

## before

    <newFunction> = o.before( <origFunction>, <beforeFunction> );

```javascript
var main = function () { console.log('main') };
var before = function () { console.log('before') };
var combined = o.before( main, before );
combined(); // Logs "before", then "main".
```

Creates a new function where the `beforeFunction` will be called before the `origFunction`.

## after

    <newFunction> = o.after( <origFunction>, <afterFunction> );

```javascript
var main = function () { console.log('main') };
var after = function () { console.log('after') };
var combined = o.after( main, after );
combined(); // Logs "main", then "after".
```

Creates a new function where the `afterFunction` will be called after the `origFunction`.

## around

    <newFunction> = o.around( <origFunction>, <aroundFunction> );

```javascript
var main = function (number) { console.log(number) };
var around = function (orig, number) { return orig(number + 1) };
var combined = o.around( main, around );
combined(2); // Logs 3.
```

Creates a new function where the `aroundFunction` will be called with an extra first argument, a function that will call the origFunction.

# Utilities

## construct

    <constructor> = o.construct( <constructor>, <prototype> );

```javascript
var Person = o.construct(
    function (args) { this.age = args.age },
    { age: 1 }
);
```

Provides shorthand for creating a new constructor with a prototype.  The `prototype` will be merged in to the `constructor`'s prototype.

## augment

    <newConstructor> = o.augment( <parentConstructor>, <constructor>, [<prototype>] )

Uses `o.around` where `parentConstructor` is the `origFunction` and `constructor` is the `aroundFunction`.  The `newConstructor`'s prototype will be set to inherit from the `parentConstructor`'s prototype, and if `prototype` is specified then it will be merged into `newConstructor`'s prototype.

Typically, in JavaScript inheritance, all that is setup is prototype inheritance.  This function takes this a step further by also inheriting the constructor function so that construction logic is maintained in the inheriting constructor.

## merge

    <object1> = o.merge( <object1>, <object2> [...] );

Takes the first object and merges all subsequent objects in to it.  The farther right in the list the object is, the higher its precedence is.

## clone

    <newObject> = o.clone( <object> );

Clones the object by returning a new one with the same keys and values, constructor, and prototype.

## has

    <boolean> = o.has( <object>, <key> );

This is just shorthand for calling `hasOwnProperty`.

# Properties

## reader

## writer

## accessor

## predicate

## clearer

## proxy
