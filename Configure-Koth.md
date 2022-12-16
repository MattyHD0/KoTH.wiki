# Configure Koth

1. To configure a koth first of all you will have to get the wand of the plugin, to get it run the command `/koth givewand`.
2. Then with the wand that you received you will have to select the area that the players will have to dominate by selecting two blocks (as in worldedit).
3. After selecting the two blocks you execute the following command `/koth create <id> <name>`.

Example:
```
                     Koth Name 
                         ↓
/koth create koth1 &b&lMountain
               ↑
            Koth ID
```
If you configured something wrong you should edit it from the `/plugins/KoTH/koths.yml` file and then reload the plugin.

Once the koth is created, if you want to delete it, you must execute `/koth delete koth1` or delete it from the `/plugins/KoTH/koths.yml` file and then execute `/koth reload`.

**Annotations**
* In the Name you can use letters, numbers, symbols, colors and spaces.
* In the ID you can use letters and numbers.
* You can't create multiple koths with the same ID but you can with the same name.
* In the other commands `/koth delete`, `/koth start`, etc. and in the schedule system you should use the ID not the Name.