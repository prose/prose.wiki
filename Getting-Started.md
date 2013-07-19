Prose is an open source web-based authoring environment for
[CMS-free websites](http://developmentseed.org/blog/2012/07/27/build-cms-free-websites/)
and designed for managing content on [GitHub](http://github.com).
Use it to create, edit, or delete files. Host your website on [GitHub Pages](http://pages.github.com)
for free, or set up your own [GitHub webhook server](http://developmentseed.org/blog/2013/05/01/introducing-jekyll-hook/).

### Features

#### Configurations for site management
Often you want to provide site maintainers access to create and edit content
but not direct access to the source code that runs a project. Or, you desire
a simple authoring environment that is focused on what matters to you.
Configurations are a powerful way to customize what's provided when managing
a site.

You can set up configurations by creating a `prose.yml` file (for non-jekyll
sites) or add configurations as an entry in `_config.yml` (on Jekyll sites)
An example configuration looks like this:

    prose:
      rooturl: '_posts'
      siteurl: 'http://prose.github.io/starter/'
      relativeLinks: 'http://prose.github.io/starter/links.jsonp'
      media: 'media'
      metadata:
        _posts:
          - name: "layout"
            field:
              element: "hidden"
              value: "blog"
          - name: "tags"
            field:
              element: "multiselect"
              label: "Add Tags"
              placeholder: "Choose Tags"
              options:
                - name: "Apples"
                  value: "apples"
                - name: "Bananas"
                  value: "bananas"
        _posts/static:
          - name: "layout"
            field:
              element: "hidden"
              value: "page"
          - name: "permalink"
            field:
              element: "text"
              label: "Permalink"
              value: ""

Learn more about configurations on the [[Configuration]] page.

#### Advanced support for [Jekyll](http://jekyllrb.com/)
Prose provides special features to Jekyll sites that includes:

- A Publish/Unpublish workflow
- Multilingual page translation support
- [Drafts](http://jekyllrb.com/docs/drafts) Management
- YAML Frontmatter Configuration.
- Full site layout previewing.

#### Markdown Features
Prose pays particular attention to Markdown files by providing a formatting
toolbar and in page previewing.

### Quick Start

If you are new to Jekyll or looking for a way to get quickly set up with Prose
the [Starter project](https://github.com/prose/starter) is a good place to
start. Simply fork this into your repository and view it on prose.io/#USERNAME/starter
