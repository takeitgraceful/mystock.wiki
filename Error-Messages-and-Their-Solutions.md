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
