# Core Components

## Get Started

* [Tutorial for building a new site using the Core Components](https://helpx.adobe.com/experience-manager/kt/sites/using/getting-started-wknd-tutorial-develop.html)
* AEM product documentation of the Core Components
  * [Author documentation](https://docs.adobe.com/docs/en/aem/6-3/author/page-authoring/default-components/core-components.html)
  * [Developer documentation](https://docs.adobe.com/docs/en/aem/6-3/develop/components/core-components.html)
* [adaptTo() 2018 hands-on lab: Bootstrapping website development with Sling Models and HTL using Core Components](https://adapt.to/2018/en/schedule/bootstrapping-website-development-with-sling-models-and-htl-using-core-components.html)
* [adaptTo() 2017 presentation of the Core Components (incl. video recording)](https://adapt.to/2017/en/schedule/extensible-components-with-sling-models-and-htl.html)

## Get Involved

* Checkout the Roadmap below, and for the top items, tell us about your needs and requirements.
* Subscribe to the [Component Round Table](https://gabrielwalt.typeform.com/to/aKeZS6) to participate in sessions about the components.
* If anything is preventing you from being able to use a component, or if it has missing features or bugs, then please open an issue describing what you'd expect.
* To contribute, we welcome very much pull requests. If your contribution represents a larger effort, then please create an issue upfront to make sure that we agree on the intent, in order to avoid rejections of contributions because of disagreeing views.

## Roadmap

Adobe is providing work-in-progress components as a technical preview. The components are found in the Sandbox folder. Please see the [`development`](https://github.com/Adobe-Marketing-Cloud/aem-core-wcm-components/tree/development) branch.

### Ordered Backlog 

Keep in mind that based on feedback, the priorities can shift and different items to the ones planned here may be worked on.

* **[Carousel](../tree/development/content/src/content/jcr_root/apps/core/wcm/sandbox/components/carousel/v1/carousel)** - new component, ready to try in sandbox
* **[Tabs/Accordion](../tree/development/content/src/content/jcr_root/apps/core/wcm/sandbox/components/tabs/v1/tabs)** - new component, ready to try in sandbox
* **[Download](../issues/217)** - new component, in RTC
* **[Video](../issues/218)** - new component, in RTC
* **[Social Media](../issues/219)** - new component, in RTC
* **[Form validation](../issues/56)** - new feature
* **[Form show/hide](../issues/19)** - new feature
* **Form** - enhancement
  * action to post JSON
  * various smaller enhancements/fixes
* **Page** - enhancement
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
* **Table of contents** - new component
  * nested list of title components with anchor support
* **Language navigation** - enhancement
  * provide variants of how to list the tree
  * allow to skip the 1st level of pages
* **Separator** - new component
  * quick win: mostly trivial
* **List** - enhancement
  * allow to list any URL (not only cq:Pages)
* **Form upload** - new component
* **Form multi-field** - new component
* **Form captcha** - new component
* **Page header/footer** - new component
* **Modal** - new component
* **AMP (Accelerated Mobile Pages) output per component** - new feature
