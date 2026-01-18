module/schema - V8 module

schema is a small utility module placeholder that shows how to wire a module into the embedded V8 runtime and return structured results. It is intended as a simple starting point you can expand to fit your workflow needs.

Learn more at https://instago.ai.

## Technical reference

Exports
- example(args)

Usage
```js
const schema = require('schema@latest');
const result = schema.example({ hello: 'world' });
```

Configuration
- None. This module does not read from env keys in `env.json`.

Examples
```js
const schema = require('schema@latest');

const res = schema.example({ id: 123, tags: ['a', 'b'] });
console.log(res);
```
