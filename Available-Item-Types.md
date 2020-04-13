When it comes to the inventory, then the indication of the type of an item plays a decisive role. This information is used to identify all items in the game and therefore also in this script. As soon as it comes to the handling of items. In all these cases in the script, a specific character string is expected for each item. It normally always starts with ```MyObjectBuilder_```. However, this prefix is set automatically by the script. This shortens the specification in the script considerably.

But to find out what kind of objects exist, you can use the following code.

```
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