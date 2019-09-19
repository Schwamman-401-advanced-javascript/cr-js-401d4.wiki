## Error-First Callback
#### Definition
1. The first argument of the callback is reserved for an error object.
2. The second argument of the callback is reserved for any successful response data. 

##### Example
`fs.readFile('/foo.txt', function(err, data) {  
  console.log(data);  
});`

## Asynchronicity 
Asynchronous programming allows multiple thing to occur simultaneously. For example, if the program is waiting on a server response it can continue to run other parts of the code and then will continue handling the server response when it is finally received. 

### Approaches
#### Callbacks
One method to handling an asynchronous function is to pass in a callback variable into the "slow" function. The callback function will contain all the code you want to run once the data/result has been received. 

```
fs.readFile(file, (err, data) => { 
  //Code you want to run 
});
```
#### Promises
As opposed to a callback function, Promises works by returning an object that represents this future event. When/if the Promise completes then it lets anyone "interested" know so that the program can continue running those parts. In the example below it'll first wait to receive back the data from readFile and then once completed the code contained in the .then() will run.
```
fs.readFile(file)
  .then(data => {
    //Code you want to run
  })
  .catch(err => {
    console.log(err);
  });
}
```
#### Async
In Javascript Async allows you to write pseudo-synchronous code the runs as an asynchronous function. This means that just the addition of a couple properly placed keywords (async & await) you can write the code in the same way you would for a synchronous function. Adding async in front of a function forces the function to return a promise. By adding await in front of an expression it then forces it to wait until the promise is returned before continuing. In the example below this means data is not assigned a value until something is returned from readFile. 
```
async function() {
  let data = await fs.readFile(file);
  //Code you want to run
}
```