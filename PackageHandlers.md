# Package Handlers

Bobcat provides utilities for uploading and installing crx packages into the AEM.

## Package installation

Consider following package:
![Package](./assets/package.png)

In order to install this package, just run following code:

```java
@Inject
private ContentInstaller installer;
//...
    installer.installCqPackage("installCqPackageTest");
```

## Upload and activate package

There is also a possibility to install upload and activate package stored in the project directory. Zip file should be placed in `src/main/content` directory.
If you wish to change package directory, just set following property:

```
content.path = my/custom/directory/
```

Example usage:

```java
@Inject
private ContentInstaller installer;
//...
    installer.activateCqPackage("activateCqPackageTest.zip")
```
