__Note: this wiki page reflects options added in the v1.0.0 branch and is subject to change__

Prose allows you to include a `_config.yml` file to your project making it easy to configure a project managed in prose. If your project was built using [Jekyll](https://github.com/mojombo/jekyll) you should already have a `_config.yml` To get started add the following line to this file:

	prose:

The following is a list of the currently supported configuration options. 

| Setting | Config | Specific to Jekyll | Description |
| ---- | ---- | ---- | ---- |
| Set Root URL | `rooturl: "DIRECTORY"` | No | Restricts authoring access to a certain directory | 
| Set Site URL | `siteurl: "Domain (e.g. http://example.com/)"` | Yes | Turns on Jekyll layout previews. Domain name of the live version of the site. | 
| Metadata defaults | [See configuration overview below](#metadata) | Yes | Removes editing yml front matter to provide clean dropdown forms to select default options |


## <a id='metadata'>Metadata Configuration</a>

### Sample `_prose.yml` metadata configuration
```
prose:
  metadata:
    _posts:
      - name: "layout"
        field:
          element: "text"
          label: "Layout"
          value: "default"
      - name: "item"
        field:
          element: "select"
          label: "Item"
          placeholder: "Select an Item"
          options:
            - name: "Item 1"
              value: "item1"
            - name: "Item 2"
              value: "item2"
          selected: "item2"
      - key: value
```

### `directory`
Define default metadata editor fields for a given directory, subdirectories will inherit these default fields.

#### `name`
String representing the YAML frontmatter key to be added.

#### `field`
Form element for entering or selecting a YAML frontmatter value matching `name` key.

##### `element`

| Metadata Editor Element | Value | HTML |
| ---- | ---- | --- |
| `button` | `boolean` |
| `checkbox` | `boolean` | `<input type="checkbox" checked="checked" />` |
| `text` | `string` | `<input type="text" name="name" value="value" />` |
| `select` | `string` | `<select name="name">`<br />`<option value="item1">Item 1</option>`<br />`<option value="item2">Item 2</option>`<br />`</input>` |
| `multiselect` | `[string, string]` | `<select name="name" multiple>`<br />`<option value="item1">Item 1</option>`<br />`<option value="item2">Item 2</option>`<br />`</input>` |
  
##### `label`
`<label for="name">label</label>`

##### `placeholder`
Placeholder text for `select` dropdowns.

##### `options`
`<option value="value">name</option>` elements for `select` dropdowns.
```
- name: "Item 1"
  value: "item1"
- name: "Item 2"
  value: "item2"
```

##### `selected`
- pre-selected `value` from `options` for `select` dropdowns.

##### `value`
- `true`/`false` for `button` and `checkbox` form elements
- default value for `text` fields

#### `key: value`
Key/value pairs will show up as raw YAML in the metadata editor.