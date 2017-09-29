
![](https://user-images.githubusercontent.com/663460/26935464-54267e9c-4c6c-11e7-86df-8cfa6658133e.png)

# **Welcome to the Wiki of Flyve MDM Inventory Library for Android**

In this wiki you will find information about:

|[Installation](#how-to-install)|[How to use](#how-to-use)  | [Inventory Specifications](https://github.com/flyve-mdm/flyve-mdm-android-inventory-agent/wiki/inventory-specifications)|[How it works](#how-it-works)|[Code Documentation](https://github.com/flyve-mdm/flyve-mdm-android-inventory-agent/wiki/code-documentation)|
|:----------:|:------------:|:-----------------------:|:---------------------:|:-----------------------:|
|Download the latest version from...|Code examples|Our own library|What you need to know|Detailed documentation of the project|


## Summary

This library helps you to create a complete inventory of your Android device: both hardware and software informations are collected. You get the data about processor, memory, drives, sensors, etc., and also the list and description of installed application on any devices in a beautifull XML as protocol compatible with FusionInventory for GLPI.

You can find more information by clicking [here](http://fusioninventory.org/documentation/dev/spec/protocol/inventory.html).

## How to install

Download the latest JAR or grab via...

- **Maven**

```xml
<dependency>
  <groupId>org.flyve</groupId>
  <artifactId>inventory</artifactId>
  <version>1.0.0</version>
  <type>pom</type>
</dependency>
```

- Insert on **build.gradle** at app level:

```
compile 'org.flyve:inventory:1.0.0'
```

- **Apache Ivy**

```
<dependency org='org.flyve' name='inventory' rev='1.0.0'>
  <artifact name='inventory' ext='pom' ></artifact>
</dependency>

```

Also you can visit [**Bintray repository**](https://bintray.com/flyve-mdm/inventory/flyve-mdm-android-inventory).

## How to use

It's easy to implement in your code just as you can see in this example:

```
InventoryTask inventoryTask = new InventoryTask(MainActivity.this, "Agent_v1.0", new InventoryTask.OnTaskCompleted() {
  @Override
  public void onTaskCompleted(String data) {
    Log.d("XML", data);
  }
});

inventoryTask.execute();
```


## How it works

This Library was created from the Fusion Inventory Agent following the [Inventory Protocol](http://fusioninventory.org/documentation/dev/spec/protocol/inventory.html "Click here to learn more").

You need Android 1.6 or API 10 at least for work.

The Flyve MDM Inventory Library for Android is a Free Software project under the [GPLv3 license](https://www.gnu.org/licenses/gpl-3.0.html)


## How to build

For build you need open terminal and put this 2 line of code:

```console
 gradle install
```

```console
gradle bintrayUpload --info
```

With the last line you can send your code to bintray.com