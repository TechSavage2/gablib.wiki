As of now there is only one plugin type supported and that is for the Markdown stripper.

The internal Markdown stripper works, but is limited. You may want to consider using a more robust
stripper such as Remark.

Example
-------

Install Remark and the Markdown stripper to your project:

```bash
$ npm i remark 
$ npm i strip-markdown 
```

Define the plugin using the `setMarkdownFunction()` function:

```JavaScript
import { remark } from 'remark';
import { setMarkdownFunction } from 'gablib/gablib.js';

async function mdStripper(markdown) {
  return await remark().use(strip).process(markdown);
}

setMarkdownFunction(mdStripper, true);
```

The last boolean is to indicate that the function is asynchronous.
