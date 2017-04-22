
# Map, filter and reduce

### Index
1. [Map](#map)
1. [Filter](#filter)
1. [Reduce](#reduce)

There are some methods available in every [data strcuture](https://github.com/malpercio/data-holder/wiki/Structures/). For sake of repetition, we'll ignore their specification in each structure, giving only a link to this page. Also, note that if you're using a custom order in a structure, it will be kept.

## Map

* **map(fx[, cb])**

  Applies a function to every single element and returns the same structure but the elements altered. If the order was altered, the structures won't de identical.

  Parameters:
  - fx : a function to be applied. Must have the following signature: `(x) => z` It will execute the function one by one;
  - cb : callback to be executed

  Returns: A new data structure of the same type with its elements altered

  Example:
  ```js
  let List = require('data-holder')('Default', 'List');
  let l = new List();
  let fx = (x) => x * x;
  l.add(1, () => {
    l.add(2, () => {
      l.add(663, () => {
        l.filter(fx, (err, l2) => {
          console.log(l2.toString())          // Prints [1,4,439569]
        });                      
      });
    });
  });

  ```

## Filter

* **filter(fx[, cb])**

  Applies a function to every single element and returns the same structure but the elements filtered.

  Parameters:
  - fx : a function to be applied. Must have the following signature: `(x) => z` It will execute the function one by one; z must be a boolean.
  - cb : callback to be executed

  Returns: A new data structure of the same type with its elements filtered

  Example:
  ```js
  let List = require('data-holder')('Default', 'List');
  let l = new List();
  let fx = (x) => x < 500;
  l.add(1, () => {
    l.add(2, () => {
      l.add(663, () => {
        l.filter(fx, (err, l2) => {
          console.log(l2.toString())                             // Prints [1,2]
        });                      
      });
    });
  });

  ```

## Reduce

* **reduce([fx, cb])**

  Applies a function to every single element and returns a value. For example, if you wanted to compute the sum of the values in a data structure.

  Parameters:
  - fx : a function to be applied. Must have the following signature: `(x , y) => z` It will execute the function two by two.
  - cb : callback to be executed

  Returns: Resulting value of fx in the data structure

  Example:
  ```js
  let List = require('data-holder')('Default', 'List');
  let l = new List();
  let fx = (x,y) => x + y;
  l.add(1, () => {
    l.add(2, () => {
      l.add(663, () => {
        l.reduce(fx, console.log);                      // Prints 666
      });
    });
  });

  ```
