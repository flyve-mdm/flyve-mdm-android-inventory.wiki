![](https://user-images.githubusercontent.com/663460/26935464-54267e9c-4c6c-11e7-86df-8cfa6658133e.png)

# **Welcome to the Wiki of Flyve MDM Inventory Library for Android!**

In this wiki you will find information about:


<table>
  <tr>
    <td align="center"><a href="https://github.com/flyve-mdm/flyve-mdm-android-inventory/wiki#how-to-install"><b>Installation</b></a></td>
    <td align="center"><a href="https://github.com/flyve-mdm/flyve-mdm-android-inventory/wiki#how-to-use"><b>How to use</b></a></td>
    <td align="center"><a href="https://github.com/flyve-mdm/flyve-mdm-android-inventory-agent/wiki/inventory-specifications"><b>Inventory Specifications</b></a></td>
    <td align="center"><a href="https://github.com/flyve-mdm/flyve-mdm-android-inventory/wiki#how-it-works"><b>How it works</b></a></td> 
  </tr>
  <tr>
    <td align="center">Download the latest version from...</td>
    <td align="center">Code examples</td>
    <td align="center">Our own library</td>
    <td align="center">What you need to know</td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/flyve-mdm/flyve-mdm-android-inventory/wiki#how-to-build"><b>How to Build</b></a></td>
    <td align="center"><a href="https://github.com/flyve-mdm/flyve-mdm-android-inventory/wiki/code-documentation"><b>Code Documentation</b></a></td>
    <td align="center" colspan="2"><a href="https://github.com/flyve-mdm/flyve-mdm-android-inventory/wiki/roadmap"><b>Roadmap</b></a></td> 
  </tr>
  <tr>
    <td align="center">Learn how</td>
    <td align="center">Detailed documentation of the project</td>
    <td align="center" colspan="2">We go further</td>
  </tr>
</table>


## Summary

This library helps you to create a complete inventory of your Android device: both hardware and software informations are collected. You get the data about networks, memory, drives, sensors, etc., and also the list and description of installed applications on any devices in a beautifull XML as protocol compatible with Fusion Inventory for GLPI.

## How to install

- **Maven**

```xml
<dependency>
  <groupId>org.flyve</groupId>
  <artifactId>inventory</artifactId>
  <version>1.0.0</version>
  <type>pom</type>
</dependency>
```

- **Gradle** 

Insert on build.gradle at app level:

```
compile 'org.flyve:inventory:1.0.0'
```

- **Apache Ivy**

```
<dependency org='org.flyve' name='inventory' rev='1.0.0'>
  <artifact name='inventory' ext='pom' ></artifact>
</dependency>
```

You can also find us on [**Bintray repository**](https://bintray.com/flyve-mdm/inventory/flyve-mdm-android-inventory).

## How to use

It's easy to implement in your code just as you can see in this example:

```
InventoryTask inventoryTask = new InventoryTask(this.context, "FlyveMDM-Agent_v1.0");

inventoryTask.getXML(new InventoryTask.OnTaskCompleted() {
  @Override
  public void onTaskSuccess(String data) {
      Log.d("mdm", data);
  }

  @Override
  public void onTaskError(Throwable error) {
    Log.e("mdm", error.getMessage());
  }
});
```

## How it works

This Library was created from the Fusion Inventory Agent following the [Inventory Protocol](http://fusioninventory.org/documentation/dev/spec/protocol/inventory.html "Click here to learn more").

You need Android 1.6 or API 10 at least for work.

The Flyve MDM Inventory Library for Android is a Free Software project under the [GPLv3 license](https://www.gnu.org/licenses/gpl-3.0.html).


## How to build

For build you need open terminal and put this 2 line of code:

```console
 gradle install
```

```console
gradle bintrayUpload --info
```

With the last line you can send your code to [Bintray](https://bintray.com/).