
# Additional notes

### Index
1. [CompareTo](#compareto)

## CompareTo

There's a mention of a `compareTo` function in the [Structures page](https://github.com/malpercio/data-holder/wiki/Structures/). If you've used Java, just do the same you'd do. If you have no idea what ?m talking about, keep reading.
`compareTo` receives two elements and compares them (wow much amaze such complications). There are three cases:

```js
let compareTo = (x, y) => {
  if (x < y){
    return -1; //Any negative will work.
  }
  if (x == y){
    return 0; //Zero. I repeat ZERO.
  }
  if (x > y){
    return 1; //Any positive will work.
  }
};
```
(I know it doesn't look too good as code, but it's self explanatory for the sake of being an example)

An example to make an OrderedList descending is as follows

```js
let compareTo = (x, y) => {
  if (x < y){
    return 1;
  }
  if (x == y){
    return 0;
  }
  if (x > y){
    return -1;
  }

  let list = new OrderedList(compareTo);
}
```