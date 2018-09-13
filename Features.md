## Exposed Libraries

The following libraries are exposed and will be available to use throughout entire application:

- `yml`: instantiated with `require('js-yaml')` ([more](https://github.com/nodeca/js-yaml))
- `xml`: instantiated with `require('fast-xml-parser')` ([more](https://github.com/NaturalIntelligence/fast-xml-parser))
- `coBody`: instantiated with `require('co-body')` ([more](https://github.com/cojs/co-body))

Example:

```js
'use strict'

module.exports = function(cuk) {
  const { fs } = cuk.pkg.core.lib
  const { xml, yaml, coBody } = cuk.pkg.util.lib
  
  let data = yaml.safeLoad(fs.readFileSync('/your/yaml/file.yml', 'utf8'))
  ...
}
```

## Added Features

- Add `xml` & `yml` as supported data/file formats. This means, you can now use both formats in configuration files, static resource files, model schema, etc; in addition of the default `json` & `js` formats.
- [Body parser middleware](https://github.com/rappopo/cuk-http/wiki/Middleware/Body-Parser) also recognise both formats automatically
- [Rappopo CUK REST](https://github.com/rappopo/cuk-rest) outputs will also yield results in both formats if it called accordingly