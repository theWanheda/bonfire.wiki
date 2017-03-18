Return the length of the longest word in the provided sentence.

Your response should be a number.

Here is my code:

```javascript
function findLongestWord(str) {
  
  //splitter creates array containing each word as an element
  var splitter = str.split(" ");
  var largest = 0;
  
  //loop cycles through each element within array and finds largest
  for (i = 0; i < splitter.length; i++) {
    if (splitter[i].length > largest) {
      largest = splitter[i].length;
    }
  }
  return largest;
}

findLongestWord("The quick brown fox jumped over the lazy dog"); //returns 6
```