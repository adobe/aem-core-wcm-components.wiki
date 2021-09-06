Component to insert a table of content that helps visitors to navigate the content of the page.

# User Story

As an author, I want to insert a table of content to my page that lists all the titles that are within the page.

# Requirements

* Lists all H1-H6 elements that are rendered on the page, regardless of which component renders them (title or teaser component, custom components, RTE, etc).
* Lists also those titles that are coming from the page template or from (nested) experience fragments.
* Links to the corresponding component on the page by using the id attribute that is set on the closest parent from the title element.
* Creates a nested list of the titles found on the page, rendering them either with UL/LI or OL/LI.
* Capability for the author to choose how to render the list (unordered list - the default, or ordered list).
* Capability for the author to restrict the start level (default being 1) and the end level (default being 6) of the titles listed.

## Extended Requirements

* Capability for the Carousel, Tabs and Accordion to automatically show potentially hidden element when navigating to it.
* Same to function also when loading a page with the hash in the url: automatically show the corresponding Carousel, Tabs and Accordion element.

# Examples

```
h1. One
h2. Two
h1. Three
h2. Four
```
