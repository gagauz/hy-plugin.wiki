## Installation:
Copy plugin jar into plugins eclipse folder.
## Usage:
Import hybris project via Import -> Hybris -> Import hybris platform.

The hybris project must have standard folder structure, i.g.:
    config/
    bin/
      custom/
      ext-.../
      plafrotm/

### You can choose what to import into workspace:
1. All required extension (default).
 Dependency for required extensions will be added as link to workspace project.
 Best for class traversing.
2. Only _custom _extensions.
Dependency for required extensions will be added as exported library of platform extension.
Best performance.
3. All required except for _platform/ext/*_ extensions
Something between options 1 and 2.

Plugin will setup class output folders as it's required for hybris. Changes in class will be visible for running server. 
JRebel plugin allows of service live reloading and mvc controller remapping.
Without JRebel only changes in method body are visible.

### Warning:
Plugins completely recreate .classpath and .project files. All natures and external builders will be removed except following _javanature, jrebelNature, remotingNature_. All project specific preferences will be removed, so you should setup them for entire workspace.


