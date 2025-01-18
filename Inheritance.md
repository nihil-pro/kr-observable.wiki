In [kr-observable](https://www.npmjs.com/package/kr-observable?activeTab=readme), inheritance does not impose any additional restrictions beyond those imposed by JavaScript itself.


```javascript
class Engine extends Observable {
  fuel = undefined // observable

  start() {}
  stop() {}
}

class GasolineEngine extends Engine {
  fuel = 'Gasoline' // observable
}

class GasEngine extends GasolineEngine {
  fuel = 'Gas or Gasoline' // observable
}

class DieselEngine extends Engine {
  fuel = 'Diesel' // observable
  fuelSystem = 'CRDi' // observable
}
```

**You can control excluded properties in an inherited class.**
```typescript
class Engine extends Observable {
  fuel = undefined // observable

  start() {}
  stop() {}
}

class GasolineEngine extends Engine {
  static ignore = ['fuel']

  fuel = 'Gasoline' // non observable
}
```
<br />

**You can use private properties as well**

Private property can be accessed through parent 
```typescript
class Engine extends Observable {
  #secret = 1

  start() {
    console.log(this.#secret)
  }
}

class GasolineEngine extends Engine {}

new GasolineEngine().start() // 1
```
But it can't be accessed directly unless it has been redefined
```typescript
class Engine extends Observable {
  #secret = 1

  start() {
    console.log(this.#secret)
  }
}

class GasolineEngine extends Engine {

  start() {
    if (!this.#secret) { return }
  }
}

new GasolineEngine().start() // SyntaxError: Private field '#secret' must be declared in an enclosing class


class DieselEngine extends Engine {
  #secret = 2

  start() {
    if (!this.#secret) { return }
    console.log(this.#secret)
  }
}

new DieselEngine().start() // 2
```

