Share your wiredep configuration to support non-default filetypes.

## Drupal Theme Files - @evanlonely

```js
drupal: {
  block: /(([ \t]*);\s*bower:*(\S*))(\n|\r|.)*?(;\s*endbower)/gi,
  detect: {
    js: /<script.*src=['"]([^'"]+)/gi,
    css: /<link.*href=['"]([^'"]+)/gi
  },
  replace: {
    js: 'scripts[] = {{filePath}}',
    css: 'stylesheets[] = {{filePath}}'
  }
}
```