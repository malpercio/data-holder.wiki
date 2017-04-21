# Structures
They're good data structure, Brent.

### Index
1. [List](#list)
1. [Linked list](#linkedlist)
1. [Ordered list](#orderedlist)
1. [Stack](#stack)
1. [Queue](#queue)

## List
The default implementation for List (a.k.a. DoubleLinkedList) is a double linked list. Can be iterated with a `for...of`.

### Constructor([compareTo])

Parameters:
  * compareTo: a function that lets you change comparisons between elements in the structure. (See compareTo)

### Available Methods
* **contains(element)**

  Verifies if certain element belongs in a list.

  Parameters:
  - element : a comparable object
  - cb : callback to be executed

  Returns: boolean / Promise

* **toString()**

  Processes a string representation of a list.

  Returns: string

* **add(element[, cb])**

  Adds an element to the end of a list.

  Parameters:
  - element : an object to be added
  - cb : callback to be executed

  Returns: nothing

* **unshift(element[, cb])**

  Adds an element to the start of a list.

  Parameters:
  - element : an object to be added
  - cb : callback to be executed

  Returns: nothing

* **pop([, cb])**

  Removes the last item from the list.

  Parameters:
  - cb : callback to be executed

  Returns: obj; the removed item

* **shift([, cb])**

  Removes the first item from the list.

  Parameters:
  - cb : callback to be executed

  Returns: obj; the removed item

* **splice(n[, cb])**

  Removes the item in the n-th place from the list.

  Parameters:
  - cb : callback to be executed

  Returns: obj; the removed item

## LinkedList
Not recommended, but there also exists a one way linked list. Can be iterated with a `for...of`.

### Constructor([compareTo])

Parameters:
  * compareTo: a function that lets you change comparisons between elements in the structure. (See compareTo)

### Available Methods
* **contains(element)**

  Verifies if certain element belongs in a list.

  Parameters:
  - element : a comparable object
  - cb : callback to be executed

  Returns: boolean / Promise

* **toString()**

  Processes a string representation of a list.

  Returns: string

* **add(element[, cb])**

  Adds an element to the end of a list.

  Parameters:
  - element : an object to be added
  - cb : callback to be executed

  Returns: nothing

* **unshift(element[, cb])**

  Adds an element to the start of a list.

  Parameters:
  - element : an object to be added
  - cb : callback to be executed

  Returns: nothing

* **pop([, cb])**

  Removes the last item from the list.

  Parameters:
  - cb : callback to be executed

  Returns: obj; the removed item

* **shift([, cb])**

  Removes the first item from the list.

  Parameters:
  - cb : callback to be executed

  Returns: obj; the removed item

* **splice(n[, cb])**

  Removes the item in the n-th place from the list.

  Parameters:
  - cb : callback to be executed

  Returns: obj; the removed item

## OrderedList
As the name implies, it's always ordered. Can be iterated with a `for...of`.


### Constructor([compareTo])

Parameters:
  * compareTo: a function that lets you change comparisons between elements in the structure. (See compareTo)

### Available Methods
* **contains(element)**

  Verifies if certain element belongs in a list.

  Parameters:
  - element : a comparable object
  - cb : callback to be executed

  Returns: boolean / Promise

* **toString()**

  Processes a string representation of a list.

  Returns: string

* **add(element[, cb])**

  Adds an element to a list.

  Parameters:
  - element : an object to be added
  - cb : callback to be executed

  Returns: nothing

* **pop([, cb])**

  Removes the last item from the list.

  Parameters:
  - cb : callback to be executed

  Returns: obj; the removed item

* **shift([, cb])**

  Removes the first item from the list.

  Parameters:
  - cb : callback to be executed

  Returns: obj; the removed item

* **splice(n[, cb])**

  Removes the item in the n-th place from the list.

  Parameters:
  - cb : callback to be executed

  Returns: obj; the removed item

## Stack
FILO structure.

### Available Methods

* **toString()**

  Processes a string representation.

  Returns: string

* **push(element[, cb])**

  Adds an element to the structure.

  Parameters:
  - element : an object to be added
  - cb : callback to be executed

  Returns: nothing

* **pop([, cb])**

  Removes the last item from the list.

  Parameters:
  - cb : callback to be executed

  Returns: obj; the removed item

* **hasNext()**

  Decides if there are any items left.
  Returns: boolean

* **empty([, cb])**

  Empties the structure.

  Parameters:
  - cb : callback to be executed

  Returns: nothing

## Queue
FIFO structure.

### Available Methods

* **toString()**

  Processes a string representation.

  Returns: string

* **push(element[, cb])**

  Adds an element to the structure.

  Parameters:
  - element : an object to be added
  - cb : callback to be executed

  Returns: nothing

* **pop([, cb])**

  Removes the last item from the list.

  Parameters:
  - cb : callback to be executed

  Returns: obj; the removed item

* **hasNext()**

  Decides if there are any items left.
  Returns: boolean

* **empty([, cb])**

  Empties the structure.

  Parameters:
  - cb : callback to be executed

  Returns: nothing
