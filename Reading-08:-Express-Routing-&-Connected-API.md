## express.Router()
The `express.Router` class can be used to create modular route handler instead of having all of the routes in the same file.  
  
##### Example:  
```
var express = require('express')
var router = express.Router()

// Defines the route
router.get('/products', function (req, res) {
  res.send('Here's all the products!')
})

module.exports = router  
```  
The router module is exported and can be used in the app:  
```
var products = require('./products-router')  
  
app.use('/products', products)  
```
### Router Middleware
Middleware provides a way to do something before a request is processed. This could be used for validating data, checking if a user is logged in, or anything else that needs to be done before responding to the user. In express to run middleware we use `app.use` with a callback function.
  
##### Example:
Adding onto the the previous example, there is now a middleware function that console.logs 'Stuff' before hitting the route callback function. 
```
var express = require('express')
var router = express.Router()

// middleware for this router
router.use(function logger(req, res, next) {
  console.log('Stuff')
  next()
})
// Defines the route
router.get('/products', function (req, res) {
  res.send('Here's all the products!')
})

module.exports = router  
```  


