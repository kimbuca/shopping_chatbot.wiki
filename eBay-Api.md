## How we aproach to ebay API
We use the npm module 'ebay-api' for node js. It aims to support ebay's trading, finding, shopping and merchandising characteristics.

more info in: https://www.npmjs.com/package/ebay-api

## Usage

npm install ebay-api
var ebay = require('ebay-api');

# Methods to use

xmlRequest(options, callback)
Makes an XML POST to an eBay API endpoints.

options must contain:

- serviceName: e.g. 'Finding'
- opType: e.g. 'findItemsAdvanced'
- appId: your eBay API application ID