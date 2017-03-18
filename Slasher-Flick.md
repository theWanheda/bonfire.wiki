"Return the remaining elements of an array after chopping off n elements from the head.

The head means the beginning of the array, or the zeroth index."

Here is my code:

```javascript
function slasher(arr, howMany) {
  for (i = 0; i < howMany; i++) 
  {
    arr.shift(arr[i]);
  }
  
  return arr;
}
slasher([1, 2, 3], 2); //returns [3]
```