There are several reasons why using classes is beneficial. No only in [kr-observable](https://www.npmjs.com/package/kr-observable).<br/>
Let's take a look at some of them, but first, we need to answer the main question: **Are classes slow?**

## Are classes slow?
Let's see. To do this, we'll use a simple benchmark.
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


These are very cool features unavailable in [object literal initializer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Object_initializer).

### A little more strongly typed code
First – when you use object literal, you need to write typescript interfaces to describe them
```typescript
interface EngineI {
  fuel: string
  start(): void
  stop(): void
}

const engine: EngineI = {
  fuel: 'Diesel',
  start() {
    // gives a spark
  },
  stop() {
    // turns power off
  },
}
```
Second – you have no guarantee that the object that partially corresponds to the interface is actually what it seems to be.
```typescript
interface EngineI {
  fuel: string
  start(): void
  stop(): void
}

interface GasStationI {
  fuel: string
  start(): void
  stop(): void,
}

const engine: EngineI = {
  fuel: 'Diesel',
  start() {
    // gives a spark
  },
  stop() {
    // turns power off
  },
}

const gasStation: GasStationI = {
  fuel: 'Diesel',
  start() {
    // calculates how much fuel is filled up
  },
  stop() {
    // takes money
  },
}

function createCar(engine: EngineI) {}

createCar(gasStation) // no typescript error
createCar(engine) // no typescript error
```

When using classes you don't need interfaces at all, because class declaration can be used as type annotation:
```tsx
class Engine {
  fuel = ''
  start() {}
  stop() {}
}

class Car {
  constructor(engine: Engine) {
    // ...
  }
}

function checkEngine(engine: Engine) {
  // ...
}
```
And you can use `instanceof` to be sure what you're working with
```typescript
class Engine {
  fuel = ''
  start() {
    // gives a spark
  }
  stop() {
    // turns power off
  }
}

class GasStation {
  fuel = ''
  start() {
    // calculates how much fuel is filled up
  }
  stop() {
    // takes money
  }
}

class Car {
  constructor(engine: Engine) {
    if (!(engine instanceof Engine)) { throw new Error()}
  }
}

new Car(new GasStation()) // Error
```

### And even more functionality
[Decorators](https://github.com/tc39/proposal-decorators) will be available soon, which will give even more opportunities to classes

## How to work with classes even easier?
Use [kr-transformer](https://www.npmjs.com/package/kr-transformer), [class-transformer](https://www.npmjs.com/package/class-transformer) or something similar.
