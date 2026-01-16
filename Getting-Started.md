**Accessing the API**

The library uses a central `API` class to provide access to all managers. Ensure that PeachPaperLib is loaded on your server before your plugin attempts to access it.

**Core Managers**

You can access specific features through these managers:
```java
// Get the Item Manager for Builders and Heads
ItemsManager items = API.getItemsManager();

// Get the Inventory Manager for GUIs
InventoryManager gui = API.getInventoryManager();

// Get the Update Manager
UpdateManager updates = API.getUpdateManager();
```