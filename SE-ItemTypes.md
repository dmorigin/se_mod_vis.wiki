A topic in itself are the ID's for the many items in SE. The object that can be used in any way has a specific ID in the form of a text. This consists of two parts. The type ID and the subtype ID. These are separated with a slash '/'. The whole thing then looks something like this: ```MyObjectBuilder_Ore/Iron```. Here for iron. The specification "MyObjectBuilder_Ore/" is the type ID. Important is the slash at the end. If no subtype ID is specified, the complete group is selected. In this example, all ores. With the specification "Iron" a special ore is then selected. In this example the ore Iron.

In the list [here](https://github.com/dmorigin/se_mod_vis/wiki/Show-all-Available-Icons) there are already a lot of possible ID's.

### Why am I telling you this?

It is very simple. When it comes to inventory, this ID automatically comes into play. Because whenever you search or filter for a certain item, you can't get around this ID. Same here. In the documentation about the [data collector "inventory"](https://github.com/dmorigin/se_mod_vis/wiki/Data-collectors#inventory) you probably already stumbled over it. There are some predefined shortcuts, but as a person I can't guess every possibility you want to do with the script. Therefore there is the possibility to work with the ID's directly.

### Syntax

The ID's follow a certain syntax. At least the ones that are important for us here. One. All ID's start with the string "MyObjectBuilder_". Then follows the name of the group. This can be for example "Ore", "Ingot" or "Component". The ID is terminated with a slash "/". _This is important!_. If you leave it out, there will be an error. The group ID is now ready. If you want to address a certain item, which is part of the group, directly, then the name of this item must follow the slash. For example "SteelPlate", "Motor", "Ice", "Stone" or "ZoneChip".

### Possibility for the output of a list

The following code is a simple example of how to output the ID's. _Please note! This is only one possible way._

```csharp
        public Program()
        {
            Runtime.UpdateFrequency = UpdateFrequency.Update100;
        }

        public void Save()
        {
        }

        public void Main(string argument, UpdateType updateSource)
        {
            StringBuilder sb = new StringBuilder();
            List<MyItemType> stored = new List<MyItemType>();

            List<IMyTerminalBlock> blocks = new List<IMyTerminalBlock>();
            GridTerminalSystem.GetBlocks(blocks);
            foreach(var block in blocks)
            {
                for (int inv = 0; inv < block.InventoryCount; inv++)
                {
                    var inventory = block.GetInventory(inv);
                    List<MyItemType> types = new List<MyItemType>();
                    inventory.GetAcceptedItems(types);

                    foreach(var type in types)
                    {
                        if (stored.FindIndex((item) => item == type) < 0)
                        {
                            stored.Add(type);
                            sb.AppendLine($"{type}");
                        }
                    }
                }
            }

            Me.CustomData = sb.ToString();
        }
```
Simply copy this code on a test platform in a programmable block. It then searches out any inventories and generates a list of all available types. This list is then stored in the ```CustomData``` field. 

On one of my test platforms with 2 inventories this will result in the list below. This list makes no claim to completeness. It varies with the items used and the available inventories.

```
MyObjectBuilder_Ore/Stone
MyObjectBuilder_Ore/Iron
MyObjectBuilder_Ore/Nickel
MyObjectBuilder_Ore/Cobalt
MyObjectBuilder_Ore/Magnesium
MyObjectBuilder_Ore/Silicon
MyObjectBuilder_Ore/Silver
MyObjectBuilder_Ore/Gold
MyObjectBuilder_Ore/Platinum
MyObjectBuilder_Ore/Uranium
MyObjectBuilder_Ore/Scrap
MyObjectBuilder_Ore/Ice
MyObjectBuilder_Ore/Organic
MyObjectBuilder_AmmoMagazine/NATO_5p56x45mm
MyObjectBuilder_AmmoMagazine/NATO_25x184mm
MyObjectBuilder_AmmoMagazine/Missile200mm
MyObjectBuilder_Component/Construction
MyObjectBuilder_Component/MetalGrid
MyObjectBuilder_Component/InteriorPlate
MyObjectBuilder_Component/SteelPlate
MyObjectBuilder_Component/Girder
MyObjectBuilder_Component/SmallTube
MyObjectBuilder_Component/LargeTube
MyObjectBuilder_Component/Motor
MyObjectBuilder_Component/Display
MyObjectBuilder_Component/BulletproofGlass
MyObjectBuilder_Component/Superconductor
MyObjectBuilder_Component/Computer
MyObjectBuilder_Component/Reactor
MyObjectBuilder_Component/Thrust
MyObjectBuilder_Component/GravityGenerator
MyObjectBuilder_Component/Medical
MyObjectBuilder_Component/RadioCommunication
MyObjectBuilder_Component/Detector
MyObjectBuilder_Component/Explosives
MyObjectBuilder_Component/SolarCell
MyObjectBuilder_Component/PowerCell
MyObjectBuilder_Component/Canvas
MyObjectBuilder_Component/ZoneChip
MyObjectBuilder_PhysicalGunObject/GoodAIRewardPunishmentTool
MyObjectBuilder_Ingot/Stone
MyObjectBuilder_Ingot/Iron
MyObjectBuilder_Ingot/Nickel
MyObjectBuilder_Ingot/Cobalt
MyObjectBuilder_Ingot/Magnesium
MyObjectBuilder_Ingot/Silicon
MyObjectBuilder_Ingot/Silver
MyObjectBuilder_Ingot/Gold
MyObjectBuilder_Ingot/Platinum
MyObjectBuilder_Ingot/Uranium
MyObjectBuilder_PhysicalGunObject/AutomaticRifleItem
MyObjectBuilder_PhysicalGunObject/PreciseAutomaticRifleItem
MyObjectBuilder_PhysicalGunObject/RapidFireAutomaticRifleItem
MyObjectBuilder_PhysicalGunObject/UltimateAutomaticRifleItem
MyObjectBuilder_OxygenContainerObject/OxygenBottle
MyObjectBuilder_GasContainerObject/HydrogenBottle
MyObjectBuilder_PhysicalGunObject/WelderItem
MyObjectBuilder_PhysicalGunObject/Welder2Item
MyObjectBuilder_PhysicalGunObject/Welder3Item
MyObjectBuilder_PhysicalGunObject/Welder4Item
MyObjectBuilder_PhysicalGunObject/AngleGrinderItem
MyObjectBuilder_PhysicalGunObject/AngleGrinder2Item
MyObjectBuilder_PhysicalGunObject/AngleGrinder3Item
MyObjectBuilder_PhysicalGunObject/AngleGrinder4Item
MyObjectBuilder_PhysicalGunObject/HandDrillItem
MyObjectBuilder_PhysicalGunObject/HandDrill2Item
MyObjectBuilder_PhysicalGunObject/HandDrill3Item
MyObjectBuilder_PhysicalGunObject/HandDrill4Item
MyObjectBuilder_PhysicalGunObject/CubePlacerItem
MyObjectBuilder_Ingot/Scrap
MyObjectBuilder_Component/ShieldComponent
MyObjectBuilder_AmmoMagazine/LaserCharge
MyObjectBuilder_AmmoMagazine/PDLaserCharge
MyObjectBuilder_AmmoMagazine/SuperLaserCharge
MyObjectBuilder_AmmoMagazine/NATO_20×102mm
MyObjectBuilder_AmmoMagazine/HEShell240mm
MyObjectBuilder_AmmoMagazine/HEShell330mm
MyObjectBuilder_AmmoMagazine/HEShell88mm
MyObjectBuilder_AmmoMagazine/HEShell355mm
MyObjectBuilder_AmmoMagazine/HEShell381mm
MyObjectBuilder_AmmoMagazine/HEShell406mm
MyObjectBuilder_AmmoMagazine/APShell406mm
MyObjectBuilder_AmmoMagazine/WolfSlug40mm
MyObjectBuilder_AmmoMagazine/ABShell40mm
MyObjectBuilder_AmmoMagazine/HEShell420mm
MyObjectBuilder_AmmoMagazine/HEShell460mm
MyObjectBuilder_AmmoMagazine/EMSlug460mm
MyObjectBuilder_AmmoMagazine/MwiUniversalEnergyCharge
MyObjectBuilder_AmmoMagazine/LaserMagazine_SmallShip
MyObjectBuilder_AmmoMagazine/LargeLaserMagazine_SmallShip
```