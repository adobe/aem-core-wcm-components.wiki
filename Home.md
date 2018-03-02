# Core Components

## Get Started

* [Tutorial to build a new site using the Core Components](https://helpx.adobe.com/experience-manager/kt/sites/using/getting-started-wknd-tutorial-develop.html)
* AEM product documentation of Core Components
  * [Author documentation](https://docs.adobe.com/docs/en/aem/6-3/author/page-authoring/default-components/core-components.html)
  * [Developer documentation](https://docs.adobe.com/docs/en/aem/6-3/develop/components/core-components.html)
* [adaptTo() 2017 presentation of the Core Components (incl. video recording)](https://adapt.to/2017/en/schedule/extensible-components-with-sling-models-and-htl.html)

## Roadmap

Adobe is providing work-in-progress components as technical preview. The components are found in the Sandbox folder. Please see the [`development`](https://github.com/Adobe-Marketing-Cloud/aem-core-wcm-components/tree/development) branch.

* **[Teaser](https://github.com/Adobe-Marketing-Cloud/aem-core-wcm-components/tree/development/content/src/content/jcr_root/apps/core/wcm/sandbox/components/teaser/v1/teaser)** – a link to a different page with an image and some text.
* **[Content Fragment](https://github.com/Adobe-Marketing-Cloud/aem-core-wcm-components/tree/development/extension/contentfragment/content/src/content/jcr_root/apps/core/wcm/extension/sandbox/components/contentfragment/v1/contentfragment)** – display the elements of content fragments.

Further, Adobe is currently working on following enhancements:

* **Update We.Retail** reference site to leverage the Core Components 2.0

### Ordered Backlog 

Keep in mind that based on feedback, the priorities can shift and different items than planned here might get worked on.

* **Teaser** - new component
  * link/CTA(s) + title + text + image
* **Image** - enhancement
  * image map support brought back
  * image flipping support brought back
  * asset tracking data attribute
  * SVG support
* **Link** - new component
  * link/CTA
* **Carousel** - new component
  * implemented as list of teaser components
* **Page** - enhancement
  * extends the new base product page component
  * allows to configure redirection target
  * allows to define a page image (in addition to the thumbnail)
  * image + teaser components to default to the page image when defined
* **Title** - enhancement
  * support anchor links
  * allow the title itself to link somewhere
* **General** - enhancement
  * externalization of URLs in JSON
* **Container** - new component
  * unified parsys
  * optional responsive layout
  * optional content inheritance
* **Embed** - new component
  * to include external content
* **Download** - new component
  * to download documents/files
* **Table of content** - new component
  * nested list of title components with anchor support
* **Language navigation** - enhancement
  * provide variants of how to list the tree
  * allow to skip the 1st level of pages
* **Separator** - new component
  * quick win: mostly trivial
* **List** - enhancement
  * allow to list any URL (not only cq:Pages)
* **Form** - enhancement
  * action to post JSON
  * various smaller enhancements/fixes
* **Form validation** - new feature
  * client &amp; server
  * configurable &amp; extensible
* **Form show/hide** - new feature
  * configurable rules to show-hide
* **Form upload** - new component
* **Form multi-field** - new component
* **Form captcha** - new component
* **Video** - new component
* **Page header/footer** - new component
* **Tabs/Accordion** - new component
* **Modal** - new component
* **AMP (Accelerated Mobile Pages) output per component** - new feature
