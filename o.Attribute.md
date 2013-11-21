    object = new o.Attribute( arguments );

```javascript
var 
```

# Arguments

## key

    key: <string>

This is the only required argument when creating an attribute and it is used as the basis of the defaults of many of the other arguments.

## argKey

    [argKey: <string>]

The key in the arguments that this attribute should pull its value from.  Defaults to the `key` argument.  If you set this to `null` then the attribute will not get a value from the arguments.

## valueKey

    [valueKey: <string>]

The key name that will be used to store the value in the object.  By default this will be the `key` with an underscore prepended.  So, if the key was `color` then the valueKey would default to `_color`.

## devoid

    [devoid: <value|function>]

Use this to set the default value for the attribute if none is provided by the arguments.  If this is set to a function then the function will be executed and expected to return a value which will be used to populate the attribute value.

Note that this default is not evaluated/assigned until the attribute value is read (it is lazy).

If you'd like the default itself to be a function then your devoid should be a function that returns a function.

## required

    [required: <true|false>]

Whether or not this attribute is required to have a defined value (remember that JavaScript's null **is** considered a defined value).

Note that the required check is only evaluated when the attribute value is read (it is lazy).

## type

    [type: <typeOfString|function|TypeObject>

Declares the validation that the value being written (whether via arguments, calling the writer, or via devoid) must pass.

Validation can be specified in three forms, 1) by passing a string which will pass if calling `typeof` on the value returns the same string, 2) by passing a function which will be called with the value as its only argument and is expected to return true or false, or 3) an [o.Type](o.Type) object.

## coerce

    [coerce: <true|false>]

Whether or not to utilize the type's coercion (if it is an o.Type object, and the type supports coercion).

Defaults to false.

## filter

    [filter: <function>]

The filter function, if present, will be called when a value is being written and is expected to return a replacement, filtered, value.  The filter is called before any validation has been attempted.

This argument is provided for the sake of simple one-off filtering.  If you want to reuse the filtering you should probably just make a type and use coercions for your filtering.

## augments

    [augments: <constructor>]

Given a constructor function this will validate that the value being written is an `instanceof` the constructor.

The same functionality can be had be creating a new `o.InstanceOfType` and assigning the type argument to it.

## chain

    [chain: <true|false>]

Be default, when writing a value, the old value is returned by the writer.  But, if chain is true the object will be returned instead, allowing you to chain together writes.

## reader

## writer

## predicate

## clearer

## proxies

# Properties

## readerMethod

## writerMethod

## accessorMethod

## predicateMethod

## clearerMethod

## proxyMethods

# Methods

## getValue

## setValue

## hasValue

## clearValue

## setValueFromArgs

## install

## rebuild