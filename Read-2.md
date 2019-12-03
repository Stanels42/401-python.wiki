## Read2 
### Modules, Containers and Testing

### Lists
Basically arrays in Python. I do have some quirks that I wanted to touch on. Namely that when used with a for loop you can use range and len() to have a more traditional for loop experience. Not always a best practice but can be helpful in some situations. Another comparison to to JS is `for x in arr` the list comparable to `.forEach()` as in `x` will be equal to each index of the array as it iterates through. Also unlike most languages you can call for negative indices on a list. This just selects the index at the end of the list instead of throwing an error. You can however add two lists together and they will just create a longer list.

### Strings
Like lists there was a strange quirk that I saw during the testing of the code challenge and that is with the `[::-1]` notation the string will be flipped. Unlike some other languages (including JavaScript) other data types will not be converted to strings when being added to one and you instead need to cast that data type to a string first.

### Tests
I'll be honest and say I really struggled to get much out of the reading but my takeaways were that the files should start with `test_` or end with `_test`. And that the format for making tests is `assert statement(Ends up true or false), 'String to display if the test failed'`. Lastly you can many tests all run off of one method within your code.