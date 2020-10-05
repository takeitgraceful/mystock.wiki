Error 1

MongoNetworkError: failed to connect to server [cluster0-shard-00-00-cnji2.mongodb.net:27017] on first connect [MongoNetworkError: connection 5 to cluster0-shard-00-00-cnji2.mongodb.net:27017 closed
    at TLSSocket.<anonymous> (/Users/jacobmcmaster-bigum/mystock/node_modules/mongodb/lib/core/connection/connection.js:372:9)
    at Object.onceWrapper (events.js:418:26)
    at TLSSocket.emit (events.js:311:20)
    at net.js:668:12
    at TCP.done (_tls_wrap.js:556:7) {
  name: 'MongoNetworkError',
  [Symbol(mongoErrorContextSymbol)]: {}


Solution 

I needed to add all ip addresses as access

at 

https://cloud.mongodb.com/v2/5e89566beeb0210933a83273#security/network/accessList

I added all IP addresses. 

Error 2

×
TypeError: Cannot read property 'apply' of undefined
(anonymous function)
node_modules/redux/es/redux.js:600
  597 | 
  598 |   return funcs.reduce(function (a, b) {
  599 |     return function () {
> 600 |       return a(b.apply(void 0, arguments));
  601 |     };
  602 |   });
  603 | }
View compiled
createStore
node_modules/redux/es/redux.js:79
  76 |     throw new Error('Expected the enhancer to be a function.');
  77 |   }
  78 | 
> 79 |   return enhancer(createStore)(reducer, preloadedState);
     | ^  80 | }
  81 | 
  82 | if (typeof reducer !== 'function') {
View compiled
Module../src/store.js
src/store.js:7
   4 | 
   5 | const initialState = {};
   6 | const middleware = [thunk];
>  7 | const store = createStore(
   8 |   rootReducer,
   9 |   initialState,
  10 |   compose(

Solution 

Dev-tools needs to be commented out in 

/Users/jacobmcmaster-bigum/mystock/client/src/store.js

const store = createStore(
  rootReducer,
  initialState,
  compose(
    applyMiddleware(...middleware),
  //  window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__()
  )
);

I may need to adjust this in order to troubleshoot later.

https://github.com/reduxjs/redux/issues/2359#issuecomment-376050171

Error: 
npm ERR! code ELIFECYCLE

Solution:
https://stackoverflow.com/questions/42308879/how-to-solve-npm-error-npm-err-code-elifecycle