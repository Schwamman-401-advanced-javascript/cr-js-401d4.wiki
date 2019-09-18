## Error-First Callback
#### Definition
1. The first argument of the callback is reserved for an error object.
2. The second argument of the callback is reserved for any successful response data. 

##### Example
`fs.readFile('/foo.txt', function(err, data) {  
  console.log(data);  
});`

#### Asynchronicity 
Asynchronous programming allows multiple thing to occur simultaneously. 