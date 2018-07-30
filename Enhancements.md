## Table generation
The main feature of [SBTabEditor](https://github.com/draeger-lab/SBTabEditor) is high extensibility of its components especially table views. End-user has the opportunity to enhance the editor with a new kind of tables in the shortest possible time. In the abstract sense, the editor implements [MVC](https://de.wikipedia.org/wiki/Model_View_Controller) model for every single table. Each [M]model is defined using a separate wrapper class in which all the necessary fields are defined and certain checks can be made when initializing the fields. The process of reverse storage of changed information into the corresponding entity is defined in the wrapper. 

_Schematic system for generating tables can be seen in this diagram:_

[[/images/TableView.png|Schematic system for generating table views]]

[!] To implement a new table user must define a new [TableType](https://github.com/draeger-lab/SBTabEditor/blob/master/src/main/java/de/sbtab/services/TableType.java) that will match the name of the displayed item in the navigation pane(TreeItem). More information about you can find in TableType class [description](https://github.com/draeger-lab/SBTabEditor/blob/master/src/main/java/de/sbtab/services/TableType.java).

If the name of the new table is set correctly: when you click on the tree element with the appropriate name - new table of this type will be generated and shown. All the listed fields of the table correspond to those specified in the specific table factory. The data displayed in the table was obtained from the corresponding wrapper.

TreeItem lable name to TableType enum conversion is done in following `getEnumFromString(Class<T> c, String string)` method of [SBTabTreeController](https://github.com/draeger-lab/SBTabEditor/blob/master/src/main/java/de/sbtab/view/SBTabTreeController.java):

```java
	/**
	 * A common method for all enums since they can't have another base class
	 */
	public static <T extends Enum<T>> T getEnumFromString(Class<T> c, String string) {
		if (c != null && string != null) {
			try {
				return Enum.valueOf(c, string.trim().replaceAll(" ", "_").toUpperCase());
			} catch (IllegalArgumentException ex) {
				//
			}
		}
		return null;
	}
```

## Menu bar
The simple menu bar can be created with help of [SBTabMenuBar](https://github.com/draeger-lab/SBTabEditor/blob/master/src/main/java/de/sbtab/utils/SBTabMenuBar.java). The `addMenuBarItem()` method returns the decorated instance of the class, which makes it possible to proceed with the extension without any need to refer to the corresponding variable while adding new items to the menu bar. Final context can be retrieved with `getContext()` method.

## Tabs generation
The process of generating tabs is relatively trivial. For a more detailed description see [SBTabTabsComposer](https://github.com/draeger-lab/SBTabEditor/blob/master/src/main/java/de/sbtab/utils/SBTabTabsComposer.java).