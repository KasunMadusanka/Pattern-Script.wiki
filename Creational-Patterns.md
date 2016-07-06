Goto : [Pattern Script Home](https://github.com/KasunMadusanka/Pattern-Script/wiki)

### Contents

1. [Singleton](#singleton)
2. [Observer](#observer)
3. [Publisher-Subscriber](#publisher-subscriber)

***

### _Singleton_
```javascript
object ps.SingletonPattern(x);  // x, can be any js object/class
```
**_example_**
```javascript
// js class for counter
function Counter(){
    var index = 0;
    return {
        increment : function(){
            index++;
            return index;
        }
    };
};
// make it singleton
Counter = ps.SingletonPattern(Counter);
var x = Counter.getInstance();
var y = Counter.getInstance();
console.log('increment form x: ' + x.increment());
console.log('increment form y: ' + y.increment());
console.log('increment form y: ' + y.increment());
console.log('increment form x: ' + x.increment());
```
_output_
```
increment form x: 1
increment form y: 2
increment form y: 3
increment form x: 4
```

***

### _Observer_
```javascript

```
**_example_**
```javascript

```
_output_
```

```

***

### _Publisher-Subscriber_
```javascript

```
**_example_**
```javascript

```
_output_
```

```
