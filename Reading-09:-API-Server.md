## router.param(name, callback)
Adds callback triggers to route parameters, where name is the name of the parameter and callback is the callback function. This allows us to run middleware on our req.params before hitting the actual route. In the example below, the callback function tries to find the user with the passed in parameter and adds it to the req object if found. If not found it can pass an error into the route callback function.

```  
router.param('user', function (req, res, next, id) {  
  // try to get the user details from the User model and attach it to the request object  
  User.find(id, function (err, user) {  
    if (err) {  
      next(err)  
    } else if (user) {  
      req.user = user  
      next()  
    } else {  
      next(new Error('failed to load user'))  
    }  
  })  
})  
```

## Mongoose Middleware
### Types
1. Document Middleware - `this` refers to the document
2. Model Middleware - `this` refers to the query
3. Aggregate Middleware - `this` refers to the aggregation object
4. Query Middleware - `this` refers to the model

### Pre and Post
#### Pre
Pre middleware is executed one after another, when each middleware calls `next`.
Example:
```
var schema = new Schema(..);
schema.pre('save', function(next) {
  // do stuff
  next();
});
```
#### Post
Post middleware is executed after the hooked method and all of its pre middleware have completed.