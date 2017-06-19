# Inventory library for Android

This library help you to create a complete inventory of your Android devices: both hardware and software informations are collected. You get the data about processor, memory, drives, sensors, etc. and also the list and description of installed application on any devices in a beautifull XML as protocol compatible with FusionInventory for GLPI.

You can find more information here: <http://fusioninventory.org/documentation/dev/spec/protocol/inventory.html>

## How to install

Download the latest JAR or grab via Maven:

```xml
<dependency>
  <groupId>com.flyvemdm</groupId>
  <artifactId>inventory</artifactId>
  <version>1.0.0</version>
  <type>pom</type>
</dependency>
```

or insert on build.gradle at app level:

```groovy
compile 'com.flyvemdm:inventory:1.0.0'
```

## How to use

It's easy to implement in your code

```java
InventoryTask inventoryTask = new InventoryTask(MainActivity.this, "Agent_v1.0", new InventoryTask.OnTaskCompleted() {
  @Override
  public void onTaskCompleted(String data) {
    Log.d("XML", data);
  }
});

inventoryTask.execute();
```

## How it works

You need Android 1.6 or API 10 at lest for work.

## How to build

For build you need open terminal and put this 2 line of code:

```console
 gradle install
```

```console
gradle bintrayUpload --info
```

With the last line you can send your code to bintray.com