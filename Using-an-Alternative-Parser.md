# Using an Alternative Parser

Using `NODE_CONFIG_PARSER` you can provide `node-config` with an alternative path from which to load the parser definitions and file types order. 

You'll need to create a new file which imports from `config/parser` and exports the same `Parser` object after modifications.

```
const Parser = require('config/parser');
// Modify using Parser API
module.exports = Parser;
```

## getParser(extension)

Get the parser for a given `extension`.

<table>
<tr><th>param</th><th>type</th><th>description</th></tr>
<tr><td>extension</td><td>string</td><td>name of the corresponding file extension</td></tr>
</table>

```
const Parser = require('config/parser');
const xmlParser = Parser.getParser('xml');
Parser.setParser('rss', xmlParser);
module.exports = Parser;
```

## setParser(extension, parser)

Get the parser for a given `extension`.

Both `filename` and `content` are provided to support both use cases, but normally you will only use one to the two. `filename` to file types which are required, such as `coffee` and `ts` files, while `content` can be used by any string parser available to you. (`ini`, `hocon` or you own custom parser, you name it!)

Note that last defined parser automatically gets priority over previous file types in the resolution order.
`setFileOrder` can be used to override default file resolution order heuristics.

<table>
<tr><th>param</th><th>type</th><th>description</th></tr>
<tr><td>extension</td><td>string</td><td>name of the corresponding file extension</td></tr>
<tr><td>parser</td><td>function</td><td>provide a parser function, which expects filename and content as arguments, and returns an object containing parsed results to be merged.
<br><br>
<table>
<tr><th>param</th><th>type</th><th>description</th></tr>
<tr><td>filename</td><td>string</td><td>an absolute path to a configuration file</td></tr>
<tr><td>content</td><td>string</td><td>the string content of the configuration file</td></tr>
</table>

</td></tr>
</table>

```
const ini = require('ini');
const Parser = require('config/parser');
Parser.setParser('ini', (filename, content) => ini.parse(content));
module.exports = Parser;
```