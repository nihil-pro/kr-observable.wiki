There are several reasons why using classes is beneficial. Let's take a look at some of them. <br>
But first, we need to answer the main question: **Are classes slow?**

## Are classes slow?
No, they are not. Let me show you. To do that, i'll use simple benchmark.
```javascript
import Benchmark from 'benchmark';

const suite = new Benchmark.Suite();
let current

suite
  .add('Class', () => {
    class Foo {
      a = 1
    }
    current = new Foo()
  })
  .add('Object ', () => {
    const foo = {
      a: 1
    }
    current = foo
  })
  .on('cycle', (event) => console.log(String(event.target)))
  .run({'async': true});
```
> Class x 887 187 ops/sec ±3.14% (86 runs sampled) <br>
> Object  x 92 137 161 ops/sec ±2.66% (86 runs sampled)

**_Oh man, it seems classes are incredibly slower..._**

Of course, this is not true. In fact, the classes were created, while objects were not. Objects are created not when they are declared, but when they are accessed for the first time. <br>
Let's modify the benchmark to ensure that objects are also created:

```javascript
import Benchmark from 'benchmark';

const suite = new Benchmark.Suite();
let current

suite
  .add('Class', () => {
    class Foo {
      a = 1
    }
    current = new Foo()
    console.log(current) // access and red 
  })
  .add('Object ', () => {
    const foo = {
      a: 1
    }
    current = foo
    console.log(current) // access and red
  })
  .on('cycle', (event) => console.log(String(event.target)))
  .run({'async': true});
```
> Class x 56 022 ops/sec ±11.55% (80 runs sampled)' <br>
> Object  x 60 159 ops/sec ±11.54% (78 runs sampled)

As you can see – they are almost the same. 

_The reason why the number of operations in the second test is significantly lower, is because I/O are relatively slow, and printing created objects to the console can take a long time._

## Reasons to use classes

### Classes provide more functionality
1. [Inheritance](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/extends)
2. [Private methods and properties](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/Private_properties)
3. [Static methods and properties](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/static)
4. [Static initialization blocks](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/Static_initialization_blocks)
<br>
These are very cool features unavailable [in](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Object_initializer) [Object literal initializer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Object_initializer).

### A little more strongly typed code
