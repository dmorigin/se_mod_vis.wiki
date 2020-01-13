A topic in itself are the ID's for the many items in SE. The object that can be used in any way has a specific ID in the form of a text. This consists of two parts. The type ID and the subtype ID. These are separated with a slash '/'. The whole thing then looks something like this: ```MyObjectBuilder_Ore/Iron```. Here for iron. The specification "MyObjectBuilder_Ore/" is the type ID. Important is the slash at the end. If no subtype ID is specified, the complete group is selected. In this example, all ores. With the specification "Iron" a special ore is then selected. In this example the ore Iron.

In the list [here](https://github.com/dmorigin/se_mod_vis/wiki/Show-all-Available-Icons) there are already a lot of possible ID's.

### Why am I telling you this?

It is very simple. When it comes to inventory, this ID automatically comes into play. Because whenever you search or filter for a certain item, you can't get around this ID. Same here. In the documentation about the [data collector "inventory"](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors#inventory) you probably already stumbled over it. There are some predefined shortcuts, but as a person I can't guess every possibility you want to do with the script. Therefore there is the possibility to work with the ID's directly.

### Syntax

The ID's follow a certain syntax. At least the ones that are important for us here. One. All ID's start with the string "MyObjectBuilder_". Then follows the name of the group. This can be for example "Ore", "Ingot", "Component" or "Datapad". The ID is terminated with a slash "/". _This is important!_. If you leave it out, there will be an error. The group ID is now ready. If you want to address a certain item, which is part of the group, directly, then the name of this item must follow the slash. For example "SteelPlate", "Motor", "Ice", "Stone" or "ZoneChip".

### Possibility for the output of a list

The following code is a simple example of how to output the ID's. All you need is a sorter. _Please note! This is only one possible way._

```csharp
public void Main(string argument, UpdateType updateSource)

{

	IMyConveyorSorter sorter = GridTerminalSystem.GetBlockWithName("Conveyor Sorter") as IMyConveyorSorter;
	if (sorter != null)
	{
		List<MyInventoryItemFilter> filters = new List<MyInventoryItemFilter>();
		sorter.GetFilterList(filters);
		Echo($"Filter:{filters.Count}");

		foreach (var filter in filters)
		{
			Echo("Type: " + filter.ItemType.TypeId + "//" + filter.ItemType.SubtypeId);
		}
	}
	else
		Echo("No sorter");

}
```