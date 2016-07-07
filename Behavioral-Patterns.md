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

**_example for DOM_**
```html
<input id="observer-input" type="text" />
<br />
<p>Output 1: <br/><span id="observer-output1"></span></p>
<p>Output 2: <br/><span id="observer-output2"></span></p>
```
```javascript
var obvInput = new ps.ObserverPattern.Subject($('#observer-input')[0]);
function observerNotifyFunc (dataFromInput) {
    this.innerText = dataFromInput;
}
var obvOutput1 = new ps.ObserverPattern.Observer($('#observer-output1')[0], observerNotifyFunc);
var obvOutput2 = new ps.ObserverPattern.Observer($('#observer-output2')[0], observerNotifyFunc);
obvInput.addObserver(obvOutput1);
obvInput.addObserver(obvOutput2);
obvInput.onkeyup = function () {
    this.notify(this.value);
};
```
_output_
```
when you type in the input text box, you will see both of <p> tags are updating
```
:arrow_up: [top](https://github.com/KasunMadusanka/Pattern-Script/wiki/Behavioral-Patterns#contents)

***

### _Publisher-Subscriber_
same as Observer, but this has functionality to subscribe for different keys in same publisher
```javascript
Class ps.PublisherSubscriberPattern.Publisher(x);  // x : js class(function) for Publisher
Class ps.PublisherSubscriberPattern.Subscriber(x, listenFunctionOnPublish);  // x : js class(function) for Subscriber, listenFunctionOnPublish: listen function to call when Publisher publish
```
**_properties / method definitions_**
```javascript
Publisher.subscriptions    // object of set of key:value pairs, where key is the subscription key and value is the array of subscribers
Publisher.subscribe(newSubscriber, key<optional>)    // add Subscriber to subscriber array of given key, key is optional ('default' will use as key if key is not provided)
Publisher.unsubscribe(subscriber, key<optional>)    // remove Subscriber from subscriber array of given key, key is optional ('default' will use as key if key is not provided)
Publisher.publish(context, key<optional>)    // publish given context to all Subscribers in subscriber array of given key, key is optional ('default' will use as key if key is not provided)

Subscriber.listen    // get or sets listen function of Subscriber
```
**_example_**
```javascript
function Teacher(){}
Teacher = new ps.PublisherSubscriberPattern.Publisher(Teacher);

function Student(){this.learningMetirial = 'some book';}
Student = new ps.PublisherSubscriberPattern.Subscriber(Student, function(teacherData){
    this.learningMetirial = teacherData;
});

var someTeacher = new Teacher();
var someStudent1 = new Student();
var someStudent2 = new Student();
// subscribe student 1 to class 1
someTeacher.subscribe(someStudent1, 'class1');
// subscribe student 2 to class 2
someTeacher.subscribe(someStudent2, 'class2');

console.log('default books');
console.log('Student 1: ' + someStudent1.learningMetirial);
console.log('Student 2: ' + someStudent2.learningMetirial);

console.log('publish book 1 to class 1');
someTeacher.publish("book 1 given to class 1", 'class1');
console.log('Student 1: ' + someStudent1.learningMetirial);
console.log('Student 2: ' + someStudent2.learningMetirial);

console.log('publish book 2 to class 2');
someTeacher.publish("book 2 given to class 2", 'class2');
console.log('Student 1: ' + someStudent1.learningMetirial);
console.log('Student 2: ' + someStudent2.learningMetirial);

console.log('unsubscribe student 1 from class 1');
someTeacher.unsubscribe(someStudent1, 'class1');

console.log('publish book 3 to class 1 and 2');
someTeacher.publish("another book 3 to class 1", 'class1');
someTeacher.publish("another book 3 to class 2", 'class2');
console.log('Student 1: ' + someStudent1.learningMetirial);
console.log('Student 2: ' + someStudent2.learningMetirial);
```
_output_
```
default books
Student 1: some book
Student 2: some book
publish book 1 to class 1
Student 1: book 1 given to class 1
Student 2: some book
publish book 2 to class 2
Student 1: book 1 given to class 1
Student 2: book 2 given to class 2
unsubscribe student 1 from class 1
publish book 3 to class 1 and 2
Student 1: book 1 given to class 1
Student 2: another book 3 to class 2
```
:arrow_up: [top](https://github.com/KasunMadusanka/Pattern-Script/wiki/Behavioral-Patterns#contents)

***