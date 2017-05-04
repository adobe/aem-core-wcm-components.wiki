# Issues

## Model Interfaces API versioning

**Current problem**: major API changes cannot be handled in the same bundle, when we want to provide the interfaces for multiple major versions

**Solutions**:

1. export all interface methods as `default`, throwing UOE, and document `@since` with the API version package; implementations are free to pick the API support they want to provide by implementing at least all methods from one API version; NO MAJOR API VERSIONS FOR INTERFACES!
2. add version number in package names (e.g. `com.adobe.cq.wcm.core.components.models.v2.*`); make present root models extend `v1` and inherit all their methods via extension
3. provide multiple bundles, one for each version of the models; they'd export different major API versions (need to take care not to overlap); each bundle has a different symbolic name / artifact ID


## Client libraries

**Current problems**: conflicting client libraries from different versions of the same component

**Solutions**:

1. Class Names & Versioning:
  - Use BEM - http://getbem.com/naming/?
  - Be more generic, and think in terms of OOCSS (Object-Oriented CSS) - http://thesassway.com/advanced/modular-css-naming-conventions?

  Whatever approach we choose for class names, we need to version CSS selectors so that it would be possible to use different versions of
  the same component on the same page.



2. On-demand loading of authoring client libraries is already handled by https://jira.corp.adobe.com/browse/CQ-4206681, where client libraries are versioned and loaded by the components' editing / design dialogs; for sites developers would conditionally load only the client libraries for the components they use, through client library aggregation (one master app client library that embeds the individual component client libraries) and / or through template / designer defined client libraries.

## Component Dialogs

**Current problem**: the Sling Resource Merger forces dialog inheritance;changes in dialog structures currently need to be replicated, as they break the inheriting components if they have customised dialogs.

**Solutions**:

1. provide option to completely disable dialog inheritance - needs https://issues.apache.org/jira/browse/SLING-5468 (currently not implemented correctly)
2. exclusions can be done by replicating partially the parent component's dialog structure and using specific `sling:*` properties; this would only work if the dialog's structure is not changed in the parent
3. increment component version every time we change a dialog...

## JavaDocs inconsistency

API documentation should be consistent for all exposed interfaces, providing the following info:

1. method description
2. `@return` - always present, with explicit details of the returned values and cases where these may vary (e.g. when `null` could be returned)
3. `@since` - always present, provide the API version

