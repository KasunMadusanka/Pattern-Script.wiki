Goto : [Pattern Script Home](https://github.com/KasunMadusanka/Pattern-Script/wiki)

### Contents

1. [Observer](#observer)
2. [Publisher-Subscriber](#publisher-subscriber)

***

### _Observer_
```javascript
Class ps.ObserverPattern.Subject(x);  // x : js class(function) for subject
Class ps.ObserverPattern.Observer(x, updateFunctionOnNotify);  // x : js class(function) for observers, updateFunctionOnNotify : update function to call when receive notification from subject
```
**_properties / method definitions_**
```javascript
Subject.observers    // get or set array of ObserverPattern.Observer
Subject.addObserver(Observer)    // add ObserverPattern.Observer to observers array
Subject.removeObserver(Observer)    // remove ObserverPattern.Observer from observers array
Subject.notify(object)    // notify all registered Observers with given object. Observer update function should do what ever to do with notification object

Observer.update    // get of sets update function of the Observer
```
**_example_**
```javascript
function Teacher(){}
Teacher = new ps.ObserverPattern.Subject(Teacher);

function Student(){ this.learningMetirial = 'some book'; }
Student = new ps.ObserverPattern.Observer(Student, function(teacherData){
    this.learningMetirial = teacherData;
});

var someTeacher = new Teacher();
var someStudent1 = new Student();
var someStudent2 = new Student();
someTeacher.addObserver(someStudent1);
someTeacher.addObserver(someStudent2);

console.log('defaults');
console.log('Student 1: ' + someStudent1.learningMetirial);
console.log('Student 2: ' + someStudent2.learningMetirial);

console.log('notify book 1');
someTeacher.notify("book 1 given by teacher");
console.log('Student 1: ' + someStudent1.learningMetirial);
console.log('Student 2: ' + someStudent2.learningMetirial);

console.log('removing student 1 from observers and notify book 2');
someTeacher.removeObserver(someStudent1);
someTeacher.notify("book 2 given by teacher");
console.log('Student 1: ' + someStudent1.learningMetirial);
console.log('Student 2: ' + someStudent2.learningMetirial);
```
_output_
```
defaults
Student 1: some book
Student 2: some book
notify book 1
Student 1: book 1 given by teacher
Student 2: book 1 given by teacher
removing student 1 from observers and notify book 2
Student 1: book 1 given by teacher
Student 2: book 2 given by teacher
```
:arrow_up: [top](https://github.com/KasunMadusanka/Pattern-Script/wiki/Behavioral-Patterns#contents)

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
:arrow_up: [top](https://github.com/KasunMadusanka/Pattern-Script/wiki/Behavioral-Patterns#contents)

***