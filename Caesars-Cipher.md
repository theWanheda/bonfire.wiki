"One of the simplest and most widely known ciphers is a Caesar cipher, also known as a shift cipher. In a shift cipher the meanings of the letters are shifted by some set amount.

A common modern use is the ROT13 cipher, where the values of the letters are shifted by 13 places. Thus 'A' ↔ 'N', 'B' ↔ 'O' and so on.

Write a function which takes a ROT13 encoded string as input and returns a decoded string.

All letters will be uppercase. Do not transform any non-alphabetic character (i.e. spaces, punctuation), but do pass them on."

Here is my code:

```javascript
function rot13(str) {
  var arr = [];
  var code;

  for (i = 0; i < str.length; i++) {
    if (str[i] == ' ') 
    {
      arr.push(' ');
    }
    else 
    {
      code = str.charCodeAt(i);
      arr.push(code);
    }
    
  }
  
  for (i = 0; i < arr.length; i++) 
  {
    if (arr[i] >= 65 && arr[i] < 78)
      arr[i] += 13;
    else if (arr[i] >= 78 && arr[i] <= 90)
      arr[i] -= 13;
  }
  
  var value;
  var decoded = [];
  for (i = 0; i < arr.length; i++) {
    if (arr[i] == " ") {
      decoded.push(arr[i]);
    }
    else {
      value = String.fromCharCode(arr[i]);
      decoded.push(value);
    }
  }
  var final_answer = decoded.join("");
  return final_answer;
}

// Change the inputs below to test
rot13("SERR PBQR PNZC");
```