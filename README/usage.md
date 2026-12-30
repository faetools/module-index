Import the module in the configuration of the site or module:

```yaml
module:
  imports:
    - path: github.com/faetools/module-index
```

Then let the home page have a JSON version:

```yaml
outputs:
  home:
    - HTML
    - RSS
    - JSON
```

Each page in `/index.json` looks like this, `tags` and `description` only where it has them:

```json
{
  "uri": "/fruit/apples/",
  "title": "Apples",
  "tags": ["fruit"],
  "description": "All about apples.",
  "content": "Apples are green or red."
}
```

`content` is the page's text up to the first `[[`. What comes after that may be for paying readers only, so it stays out.
