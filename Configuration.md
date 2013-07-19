Configurations are managed as a text based document. To start, create a
`prose.yml` file in the root of your project contents. __Note:__ If your
project uses [Jekyll](https://github.com/mojombo/jekyll) add any configurations
as an entry in `_config.yml`.

Like YAML docs, options are nested after defining `prose:` as the heading:

```yaml
prose:
    # Configurations ...
```

### Options

| Setting | Jekyll Specific? | Description |
| ---- | ---- | ---- |
| `rooturl: "DIRECTORY NAME"` | No | Restricts authoring access to a directory |
| `siteurl: "http://domain-name.com"` | Yes | Turns on Jekyll live previews. The url is the homepage of the live site. |
| `site:` | Yes | This field accepts a list of absolute .jsonp paths to content that is loaded during Jekyll live previews. This is particularly useful for building out tags or categories that should be present during preview. |
| `media: "DIRECTORY NAME"` | No | Specify a media directory uploading images defaults to. When media is added to this directory, a listing of available assets is populated from the image dropdown link on markdown files |
| `relativeLinks: "ABSOLUTE-URL.jsonp"` | No | Display's a list of links to a user from the link dropdown on markdown files. The url should be jsonp and structured as an array of objects in the following format: ```js{"text": "Local Link", "href": "http://mapbox.com" }``` |
| [See options below](#metadata) | Yes | Removes editing yml front matter to provide clean dropdown forms to select default options |

### <a id='metadata'>Metadata Configuration</a>

#### directory
Define default metadata editor fields for a given directory, subdirectories will inherit these default fields.

##### name
String representing the YAML frontmatter key to be added.

##### field
Form element for entering or selecting a YAML frontmatter value matching `name` key.

##### element

| Metadata Editor Element | Value | HTML |
| ---- | ---- | --- |
| `button` | `boolean` |
| `checkbox` | `boolean` | `<input type="checkbox" checked="checked" />` |
| `text` | `string` | `<input type="text" name="name" value="value" data-type="text" />` |
| `number` | `number` | `<input type="text" name="name" value="value" data-type="number" />` |
| `select` | `string` | `<select name="name">`<br />`<option value="item1">Item 1</option>`<br />`<option value="item2">Item 2</option>`<br />`</select>` |
| `multiselect` | `[string, string]` | `<select name="name" multiple>`<br />`<option value="item1">Item 1</option>`<br />`<option value="item2">Item 2</option>`<br />`</select>` |
| `hidden` | `yaml` | `<input type="hidden" value="JSON.stringify(jsyaml.load(yaml))" />` |

##### label
`<label for="name">label</label>`

##### placeholder
Placeholder text for `select` dropdowns.

##### options
`<option value="value">name</option>` elements for `select` dropdowns.
```
- name: "Item 1"
  value: "item1"
- name: "Item 2"
  value: "item2"
```

##### selected
- pre-selected `value` from `options` for `select` dropdowns.

##### value
- `true`/`false` for `button` and `checkbox` form elements
- default value for `text` fields
- raw YAML metadata for `hidden` fields


### Working with content types in prose

Not all content is the same. Jekyll sites can have blogs, static pages,
you name it! By structuring the type of content on your site into
sub-directories you can create custom default metadata for each.

```yaml
prose:
    metadata:
      _posts:
        - name: "category"
          field:
            element: "hidden"
            value: "articles"
      _posts/blog:
        - name: "category"
          field:
            element: "hidden"
            value: "blog"
```

### Is there a list of example configurations anywhere?

Yes! An ever growing one that you can add to as well. Check out [[Sites Using Prose]]
