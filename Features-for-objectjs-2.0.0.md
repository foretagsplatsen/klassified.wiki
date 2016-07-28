Features that would be nice to have in objectjs 2.0.0

## Introduce `new` to instantiate classes

This will allow classes to have meta-classes, thus allow inheritance on class-side.


## Change subclass to take a map instead of a function 

Today creating a subclass looks like: 

```js
var myClass = object.subclass(function(that, my){
    // ...
});

myClass.class(function(that){
    // ...
});
```

I would like something like:

```js
var myClass = object.subclass({
    builder: function(that, my) {
        // ...
    },
    classBuilder: function(that) {
        // ...
    },
    isSingleton: true,
    isAbstract: false,
    isXXX: true
});
```