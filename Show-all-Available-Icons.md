SE provides various icons by default. They are available via the Sprite Engine and can be displayed in VIS as Graphic [Icons](https://github.com/dmorigin/se_mod_vis/wiki/Graphic-Icon). Which ones are available can be displayed with some code.

```csharp
IMyTextSurface surface_ = null;
public void setupSurface(IMyTextSurface surface)
{
	surface_ = surface;
	surface_.WriteText("");
	surface_.Script = "";
	surface_.ContentType = ContentType.SCRIPT;
	surface_.Font = "DEBUG";
	surface_.FontSize = 1f;
	surface_.TextPadding = 0f;

	surface_.BackgroundColor = Color.Black;
	surface_.ScriptBackgroundColor = Color.Black;
}


public Program()
{
	Runtime.UpdateFrequency = UpdateFrequency.Update100;
	setupSurface(Me.GetSurface(0));
}

public void Save()
{
}


int index = 0;
string list = "";
public void Main(string argument, UpdateType updateSource)
{
	List<string> sprites = new List<string>();
	surface_.GetSprites(sprites);

	using (MySpriteDrawFrame frame = surface_.DrawFrame())
	{
		string sprite = sprites[index++];

		list += $"Sprite:{sprite}\n";

		MySprite texName = MySprite.CreateText(sprite, "debug", Color.White, 0.8f, TextAlignment.CENTER);
		texName.Position = ((surface_.TextureSize - surface_.SurfaceSize) * 0.5f) + new Vector2(surface_.TextureSize.X * 0.5f, 12f);
		frame.Add(texName);


		MySprite texture = MySprite.CreateSprite(sprite, surface_.TextureSize * 0.5f, surface_.TextureSize * 0.4f);
		texture.Color = Color.Aquamarine;
		frame.Add(texture);
	}

	if (index >= sprites.Count) {
		index = 0;
		Me.CustomData = list;
		list = "";
	}
}
```

![](https://github.com/dmorigin/se_mod_vis/blob/master/graphics/doc_available_sprites_1.jpg)

Sprites that are available on my computer. **This list has no claim on completeness and correctness!** Depending on the version of the game and installed mods the list may change. So you have to see for yourself which sprites are available on your computer.
```
Sprite:Offline
Sprite:Online
Sprite:Arrow
Sprite:Cross
Sprite:Danger
Sprite:No Entry
Sprite:Construction
Sprite:White screen
Sprite:Grid
Sprite:DecorativeBracketLeft
Sprite:DecorativeBracketRight
Sprite:SquareTapered
Sprite:SquareSimple
Sprite:IconEnergy
Sprite:IconHydrogen
Sprite:IconOxygen
Sprite:IconTemperature
Sprite:AH_GravityHudNegativeDegrees
Sprite:AH_GravityHudPositiveDegrees
Sprite:AH_TextBox
Sprite:AH_PullUp
Sprite:AH_VelocityVector
Sprite:AH_BoreSight
Sprite:RightTriangle
Sprite:Triangle
Sprite:Circle
Sprite:SemiCircle
Sprite:CircleHollow
Sprite:SquareHollow
Sprite:UVChecker
Sprite:OutOfOrder
Sprite:StoreBlock2
Sprite:LCD_Economy_Charts
Sprite:LCD_Economy_SC_Here
Sprite:LCD_Economy_Coins
Sprite:LCD_Economy_SingleCoin
Sprite:LCD_Economy_SC_Logo
Sprite:LCD_Economy_SC_Blueprint
Sprite:LCD_Economy_SC_Logo_2
Sprite:LCD_Economy_Faction_1
Sprite:LCD_Economy_Poster_1
Sprite:LCD_Economy_Trade
Sprite:LCD_Economy_Clear
Sprite:LCD_Economy_Graph
Sprite:LCD_Economy_Graph_2
Sprite:LCD_Economy_Graph_3
Sprite:LCD_Economy_Graph_4
Sprite:LCD_Economy_Graph_5
Sprite:LCD_Economy_SE_Logo_1
Sprite:LCD_Economy_SE_Logo_2
Sprite:LCD_Economy_Blueprint_2
Sprite:LCD_Economy_Blueprint_3
Sprite:LCD_Economy_Trinity
Sprite:LCD_Economy_KeenSWH
Sprite:LCD_Economy_Badge
Sprite:LCD_Economy_Vending_Bg
Sprite:Screen_LoadingBar
Sprite:Screen_LoadingBar2
Sprite:LCD_Economy_Detail
Sprite:MyObjectBuilder_AmmoMagazine/NATO_5p56x45mm
Sprite:MyObjectBuilder_AmmoMagazine/NATO_25x184mm
Sprite:MyObjectBuilder_AmmoMagazine/Missile200mm
Sprite:MyObjectBuilder_Component/Construction
Sprite:MyObjectBuilder_Component/MetalGrid
Sprite:MyObjectBuilder_Component/InteriorPlate
Sprite:MyObjectBuilder_Component/SteelPlate
Sprite:MyObjectBuilder_Component/Girder
Sprite:MyObjectBuilder_Component/SmallTube
Sprite:MyObjectBuilder_Component/LargeTube
Sprite:MyObjectBuilder_Component/Motor
Sprite:MyObjectBuilder_Component/Display
Sprite:MyObjectBuilder_Component/BulletproofGlass
Sprite:MyObjectBuilder_Component/Superconductor
Sprite:MyObjectBuilder_Component/Computer
Sprite:MyObjectBuilder_Component/Reactor
Sprite:MyObjectBuilder_Component/Thrust
Sprite:MyObjectBuilder_Component/GravityGenerator
Sprite:MyObjectBuilder_Component/Medical
Sprite:MyObjectBuilder_Component/RadioCommunication
Sprite:MyObjectBuilder_Component/Detector
Sprite:MyObjectBuilder_Component/Explosives
Sprite:MyObjectBuilder_Component/SolarCell
Sprite:MyObjectBuilder_Component/PowerCell
Sprite:MyObjectBuilder_Component/Canvas
Sprite:MyObjectBuilder_Component/ZoneChip
Sprite:MyObjectBuilder_PhysicalGunObject/GoodAIRewardPunishmentTool
Sprite:MyObjectBuilder_Ore/Stone
Sprite:MyObjectBuilder_Ore/Iron
Sprite:MyObjectBuilder_Ore/Nickel
Sprite:MyObjectBuilder_Ore/Cobalt
Sprite:MyObjectBuilder_Ore/Magnesium
Sprite:MyObjectBuilder_Ore/Silicon
Sprite:MyObjectBuilder_Ore/Silver
Sprite:MyObjectBuilder_Ore/Gold
Sprite:MyObjectBuilder_Ore/Platinum
Sprite:MyObjectBuilder_Ore/Uranium
Sprite:MyObjectBuilder_Ingot/Stone
Sprite:MyObjectBuilder_Ingot/Iron
Sprite:MyObjectBuilder_Ingot/Nickel
Sprite:MyObjectBuilder_Ingot/Cobalt
Sprite:MyObjectBuilder_Ingot/Magnesium
Sprite:MyObjectBuilder_Ingot/Silicon
Sprite:MyObjectBuilder_Ingot/Silver
Sprite:MyObjectBuilder_Ingot/Gold
Sprite:MyObjectBuilder_Ingot/Platinum
Sprite:MyObjectBuilder_Ingot/Uranium
Sprite:MyObjectBuilder_PhysicalGunObject/AutomaticRifleItem
Sprite:MyObjectBuilder_PhysicalGunObject/PreciseAutomaticRifleItem
Sprite:MyObjectBuilder_PhysicalGunObject/RapidFireAutomaticRifleItem
Sprite:MyObjectBuilder_PhysicalGunObject/UltimateAutomaticRifleItem
Sprite:MyObjectBuilder_OxygenContainerObject/OxygenBottle
Sprite:MyObjectBuilder_GasContainerObject/HydrogenBottle
Sprite:MyObjectBuilder_PhysicalGunObject/WelderItem
Sprite:MyObjectBuilder_PhysicalGunObject/Welder2Item
Sprite:MyObjectBuilder_PhysicalGunObject/Welder3Item
Sprite:MyObjectBuilder_PhysicalGunObject/Welder4Item
Sprite:MyObjectBuilder_PhysicalGunObject/AngleGrinderItem
Sprite:MyObjectBuilder_PhysicalGunObject/AngleGrinder2Item
Sprite:MyObjectBuilder_PhysicalGunObject/AngleGrinder3Item
Sprite:MyObjectBuilder_PhysicalGunObject/AngleGrinder4Item
Sprite:MyObjectBuilder_PhysicalGunObject/HandDrillItem
Sprite:MyObjectBuilder_PhysicalGunObject/HandDrill2Item
Sprite:MyObjectBuilder_PhysicalGunObject/HandDrill3Item
Sprite:MyObjectBuilder_PhysicalGunObject/HandDrill4Item
Sprite:MyObjectBuilder_Ore/Scrap
Sprite:MyObjectBuilder_Ingot/Scrap
Sprite:MyObjectBuilder_Ore/Ice
Sprite:MyObjectBuilder_Ore/Organic
Sprite:MyObjectBuilder_TreeObject/DesertTree
Sprite:MyObjectBuilder_TreeObject/DesertTreeDead
Sprite:MyObjectBuilder_TreeObject/LeafTree
Sprite:MyObjectBuilder_TreeObject/PineTree
Sprite:MyObjectBuilder_TreeObject/PineTreeSnow
Sprite:MyObjectBuilder_TreeObject/LeafTreeMedium
Sprite:MyObjectBuilder_TreeObject/DesertTreeMedium
Sprite:MyObjectBuilder_TreeObject/DesertTreeDeadMedium
Sprite:MyObjectBuilder_TreeObject/PineTreeMedium
Sprite:MyObjectBuilder_TreeObject/PineTreeSnowMedium
Sprite:MyObjectBuilder_TreeObject/DeadBushMedium
Sprite:MyObjectBuilder_TreeObject/DesertBushMedium
Sprite:MyObjectBuilder_TreeObject/LeafBushMedium_var1
Sprite:MyObjectBuilder_TreeObject/LeafBushMedium_var2
Sprite:MyObjectBuilder_TreeObject/PineBushMedium
Sprite:MyObjectBuilder_TreeObject/SnowPineBushMedium
Sprite:MyObjectBuilder_ConsumableItem/ClangCola
Sprite:MyObjectBuilder_ConsumableItem/CosmicCoffee
Sprite:MyObjectBuilder_Datapad/Datapad
Sprite:MyObjectBuilder_Package/Package
Sprite:MyObjectBuilder_ConsumableItem/Medkit
Sprite:MyObjectBuilder_ConsumableItem/Powerkit
Sprite:MyObjectBuilder_PhysicalObject/SpaceCredit
Sprite:MyObjectBuilder_Component/ShieldComponent
Sprite:MyObjectBuilder_AmmoMagazine/LaserCharge
Sprite:MyObjectBuilder_AmmoMagazine/PDLaserCharge
Sprite:MyObjectBuilder_AmmoMagazine/SuperLaserCharge
Sprite:MyObjectBuilder_AmmoMagazine/NATO_20×102mm
Sprite:MyObjectBuilder_AmmoMagazine/HEShell240mm
Sprite:MyObjectBuilder_AmmoMagazine/HEShell330mm
Sprite:MyObjectBuilder_AmmoMagazine/HEShell88mm
Sprite:MyObjectBuilder_AmmoMagazine/HEShell355mm
Sprite:MyObjectBuilder_AmmoMagazine/HEShell381mm
Sprite:MyObjectBuilder_AmmoMagazine/HEShell406mm
Sprite:MyObjectBuilder_AmmoMagazine/APShell406mm
Sprite:MyObjectBuilder_AmmoMagazine/WolfSlug40mm
Sprite:MyObjectBuilder_AmmoMagazine/ABShell40mm
Sprite:MyObjectBuilder_AmmoMagazine/HEShell420mm
Sprite:MyObjectBuilder_AmmoMagazine/HEShell460mm
Sprite:MyObjectBuilder_AmmoMagazine/EMSlug460mm
Sprite:MyObjectBuilder_AmmoMagazine/MwiUniversalEnergyCharge
Sprite:MyObjectBuilder_AmmoMagazine/LaserMagazine_SmallShip
Sprite:MyObjectBuilder_AmmoMagazine/LargeLaserMagazine_SmallShip
Sprite:Textures\FactionLogo\Empty.dds
Sprite:Textures\FactionLogo\PirateIcon.dds
Sprite:Textures\FactionLogo\Spiders.dds
Sprite:Textures\FactionLogo\Miners\MinerIcon_1.dds
Sprite:Textures\FactionLogo\Miners\MinerIcon_2.dds
Sprite:Textures\FactionLogo\Miners\MinerIcon_3.dds
Sprite:Textures\FactionLogo\Miners\MinerIcon_4.dds
Sprite:Textures\FactionLogo\Traders\TraderIcon_1.dds
Sprite:Textures\FactionLogo\Traders\TraderIcon_2.dds
Sprite:Textures\FactionLogo\Traders\TraderIcon_3.dds
Sprite:Textures\FactionLogo\Traders\TraderIcon_4.dds
Sprite:Textures\FactionLogo\Traders\TraderIcon_5.dds
Sprite:Textures\FactionLogo\Builders\BuilderIcon_1.dds
Sprite:Textures\FactionLogo\Builders\BuilderIcon_2.dds
Sprite:Textures\FactionLogo\Builders\BuilderIcon_3.dds
Sprite:Textures\FactionLogo\Builders\BuilderIcon_4.dds
Sprite:Textures\FactionLogo\Builders\BuilderIcon_5.dds
Sprite:Textures\FactionLogo\Builders\BuilderIcon_6.dds
Sprite:Textures\FactionLogo\Builders\BuilderIcon_7.dds
Sprite:Textures\FactionLogo\Builders\BuilderIcon_8.dds
Sprite:Textures\FactionLogo\Builders\BuilderIcon_9.dds
Sprite:Textures\FactionLogo\Builders\BuilderIcon_10.dds
Sprite:Textures\FactionLogo\Builders\BuilderIcon_11.dds
Sprite:Textures\FactionLogo\Builders\BuilderIcon_12.dds
Sprite:Textures\FactionLogo\Builders\BuilderIcon_13.dds
Sprite:Textures\FactionLogo\Builders\BuilderIcon_14.dds
Sprite:Textures\FactionLogo\Builders\BuilderIcon_15.dds
Sprite:Textures\FactionLogo\Builders\BuilderIcon_16.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_1.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_2.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_3.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_4.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_5.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_6.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_7.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_8.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_9.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_10.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_11.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_12.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_13.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_14.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_15.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_16.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_17.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_18.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_19.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_20.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_21.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_22.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_23.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_24.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_26.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_27.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_28.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_29.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_30.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_31.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_32.dds
Sprite:Textures\FactionLogo\Others\OtherIcon_33.dds
```
