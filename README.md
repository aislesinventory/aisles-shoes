# aisles-shoes

The official CLI and JavaScript client for [Aisles Shoes](https://aislesinventory-shoes.com/): which stores have a shoe in stock, by size, brand and color. Read-only, no key.

```sh
npx -y aisles-shoes search "nike sneakers" --city chicago
npx -y aisles-shoes ask "where can I buy nike sneakers in miami"
```

```js
const { createClient } = require('aisles-shoes');
const aisles = createClient(); // https://aislesinventory-shoes.com
const r = await aisles.search({ q: 'nike sneakers', city: 'chicago' });
```

API docs: https://aislesinventory-shoes.com/developers · OpenAPI: https://aislesinventory-shoes.com/openapi.json · MCP: https://aislesinventory-shoes.com/mcp
