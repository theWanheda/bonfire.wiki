Repeat a given string (first argument) num times (second argument). Return an empty string if num is not a positive number.

Here is my code:

```javascript
function repeatStringNumTimes(str, num) {
  var repeat = "";
  
  if (num === 0) 
  {
    return str;
  }
  else 
  {
    for (i = 0; i < num; i++) 
    {
      repeat += str;
    }
  }
  return repeat;
}

repeatStringNumTimes("abc", 0);
```