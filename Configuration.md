__Note: this wiki page reflects options added in the v1.0.0 branch and is subject to change__

Prose allows you to include a `_config.yml` file to your project making it easy to configure a project managed in prose. If your project was built using [Jekyll](https://github.com/mojombo/jekyll) you should already have a `_config.yml` To get started add the following line to this file:

	prose:

The following is a list of the currently supported configuration options. 

| Setting | Config | Specific to Jekyll | Description |
| ---- | ---- | ---- | ---- |
| Set Root URL | rooturl: "DIRECTORY" | No | Restricts authoring access to a certain directory | 
| Set Site URL | siteurl: "Domain (e.g. http://example.com/)" | No | Domain name of the live version of the site. If present, Prose will pull assets from this domain and show previews in full layout | 
| Metadata defaults | [See configuration overview below](#metadata) | Yes | Removes editing yml front matter to provide clean dropdown forms to select default options |


### <a id='metadata'>Metadata Configuration</a>

TODO 