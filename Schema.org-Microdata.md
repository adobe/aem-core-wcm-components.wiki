Where relevant, component markup should be annotated with [Schema.org vocabulary](https://schema.org/docs/schemas.html) to improve the way the component is represented in Search Engine Results Pages (SERPs). Schema.org is recognized by all major search engines.

### Contents
* [Schema.org Example](#schemaorg-example)
* [When to use Schema.org Microdata](#when-to-use-schemaorg-microdata)
* [Verifying Schema.org Microdata](#verifying-schemaorg-microdata)

## Schema.org Example

The [Image Component](https://github.com/adobe/aem-core-wcm-components/blob/master/content/src/content/jcr_root/apps/core/wcm/components/image/v2/image/image.html) uses Schema.org vocabulary. It produces markup similar to:
```html
<div itemscope="" itemtype="http://schema.org/ImageObject">
  <img src="rio.jpg" itemprop="contentUrl" alt="Sunset at Rio De Janeiro airport" title="Finally landed in Brazil">
  <meta itemprop="caption" content="First day in Brazil">
</div>
```

Resulting in the following Schema:
* **@type** `ImageObject`
* **contentUrl** `https://mysite.com/rio.jpg`
* **caption** `First day in Brazil`

[↑ Back to top](#contents)

## When to use Schema.org Microdata
Common Schema use-cases include creative works, events, people and places. For many components, there won't be a schema suitable for the markup that is produced. 

For new components, check the [Schema.org schemas](https://schema.org/docs/schemas.html) list.

For components already using a schema (e.g. [ImageObject](https://schema.org/ImageObject) in the Image Component example), check for any additional properties that may be applied.

[↑ Back to top](#contents)

## Verifying Schema.org Microdata
The Google [Structured Data Testing Tool](http://www.google.com/webmasters/tools/richsnippets) is a great tool for verifying the microdata from a markup snippet or page URL. 

[↑ Back to top](#contents)
