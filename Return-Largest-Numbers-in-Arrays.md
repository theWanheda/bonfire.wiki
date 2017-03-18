Return an array consisting of the largest number from each provided sub-array. For simplicity, the provided array will contain exactly 4 sub-arrays.

Remember, you can iterate through an array with a simple for loop, and access each member with array syntax arr[i].

Here is my code:

```javascript
function largestOfFour(arr) {
  var largest_num;
  var largest_arr = [];
  for (i = 0; i < arr.length; i++) 
  {
    largest_num = 0;
   for (z = 0; z < arr[i].length; z++) 
   {
     if (arr[i][z] > largest_num) 
     {
       largest_num = arr[i][z];
     }
   }
    largest_arr.push(largest_num);
  }
  return largest_arr;
}
//returns [5, 27, 39, 1001]
largestOfFour([[4, 5, 1, 3], [13, 27, 18, 26], [32, 35, 37, 39], [1000, 1001, 857, 1]]);
```