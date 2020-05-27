Below is a list of some blocks that are often used in such a scenario.

The list was created with the following code.
```csharp
Dictionary<string, List<ITerminalProperty>> properties = new Dictionary<string, List<ITerminalProperty>>();
Func<IMyTerminalBlock, string> typeId = (blk) => $"{blk.BlockDefinition.TypeIdString}";

List<IMyTerminalBlock> blocks = new List<IMyTerminalBlock>();
GridTerminalSystem.GetBlocks(blocks);
foreach(var block in blocks)
{
	List<ITerminalProperty> props = new List<ITerminalProperty>();
	block.GetProperties(props);

	if (!properties.ContainsKey(typeId(block)))
		properties.Add(typeId(block), props);
}

StringBuilder sb = new StringBuilder();
foreach(var key in properties.Keys)
{
	sb.AppendLine($"* **{key}**");
	foreach(var prop in properties[key])
		sb.AppendLine($"  * {prop.Id}: {prop.TypeName}");
}
Me.CustomData = sb.ToString();
```

### Output:

* **MyObjectBuilder_BatteryBlock**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * ChargeMode: Int64
* **MyObjectBuilder_OxygenGenerator**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * UseConveyor: Boolean
  * Auto-Refill: Boolean
* **MyObjectBuilder_Thrust**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * Override: Single
* **MyObjectBuilder_Gyro**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * Power: Single
  * Override: Boolean
  * Yaw: Single
  * Pitch: Single
  * Roll: Single
* **MyObjectBuilder_Cockpit**
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * ControlThrusters: Boolean
  * ControlWheels: Boolean
  * ControlGyros: Boolean
  * HandBrake: Boolean
  * DampenersOverride: Boolean
  * HorizonIndicator: Boolean
  * MainCockpit: Boolean
  * Content: Int64
  * ScriptForegroundColor: Color
  * ScriptBackgroundColor: Color
  * Font: Int64
  * FontSize: Single
  * FontColor: Color
  * alignment: Int64
  * TextPaddingSlider: Single
  * BackgroundColor: Color
  * ChangeIntervalSlider: Single
  * PreserveAspectRatio: Boolean
* **MyObjectBuilder_MyProgrammableBlock**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * ConsoleCommand: StringBuilder
  * Content: Int64
  * ScriptForegroundColor: Color
  * ScriptBackgroundColor: Color
  * Font: Int64
  * FontSize: Single
  * FontColor: Color
  * alignment: Int64
  * TextPaddingSlider: Single
  * BackgroundColor: Color
  * ChangeIntervalSlider: Single
  * PreserveAspectRatio: Boolean
* **MyObjectBuilder_HydrogenEngine**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
* **MyObjectBuilder_TextPanel**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * Title: StringBuilder
  * Content: Int64
  * ScriptForegroundColor: Color
  * ScriptBackgroundColor: Color
  * Font: Int64
  * FontSize: Single
  * FontColor: Color
  * alignment: Int64
  * TextPaddingSlider: Single
  * BackgroundColor: Color
  * ChangeIntervalSlider: Single
  * PreserveAspectRatio: Boolean
  * DS-D_Report: Int64
* **MyObjectBuilder_Reactor**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * UseConveyor: Boolean
* **MyObjectBuilder_SolarPanel**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
* **MyObjectBuilder_WindTurbine**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
* **MyObjectBuilder_MotorSuspension**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * Weld speed: Single
  * Force weld: Boolean
  * SafetyDetach: Single
  * ShareInertiaTensor: Boolean
  * Steering: Boolean
  * Propulsion: Boolean
  * Braking: Boolean
  * AirShock: Boolean
  * InvertSteering: Boolean
  * InvertPropulsion: Boolean
  * MaxSteerAngle: Single
  * Power: Single
  * Strength: Single
  * Height: Single
  * Friction: Single
  * Speed Limit: Single
  * Propulsion override: Single
  * Steer override: Single
* **MyObjectBuilder_AirVent**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * Depressurize: Boolean
* **MyObjectBuilder_Door**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * Open: Boolean
  * AnyoneCanUse: Boolean
* **MyObjectBuilder_ConveyorSorter**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * DrainAll: Boolean
  * blacklistWhitelist: Int64
* **MyObjectBuilder_ExtendedPistonBase**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * Weld speed: Single
  * Force weld: Boolean
  * SafetyDetach: Single
  * ShareInertiaTensor: Boolean
  * Velocity: Single
  * UpperLimit: Single
  * LowerLimit: Single
  * MaxImpulseAxis: Single
  * MaxImpulseNonAxis: Single
* **MyObjectBuilder_MotorStator**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * Weld speed: Single
  * Force weld: Boolean
  * SafetyDetach: Single
  * ShareInertiaTensor: Boolean
  * RotorLock: Boolean
  * Torque: Single
  * BrakingTorque: Single
  * Velocity: Single
  * LowerLimit: Single
  * UpperLimit: Single
  * Displacement: Single
* **MyObjectBuilder_JumpDrive**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * Recharge: Boolean
  * JumpDistance: Single
* **MyObjectBuilder_Refinery**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * UseConveyor: Boolean
* **MyObjectBuilder_Assembler**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * UseConveyor: Boolean
  * slaveMode: Boolean
* **MyObjectBuilder_AirtightHangarDoor**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * Open: Boolean
  * AnyoneCanUse: Boolean
* **MyObjectBuilder_OxygenTank**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * Stockpile: Boolean
  * Auto-Refill: Boolean
* **MyObjectBuilder_RemoteControl**
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * ControlThrusters: Boolean
  * ControlWheels: Boolean
  * ControlGyros: Boolean
  * HandBrake: Boolean
  * DampenersOverride: Boolean
  * HorizonIndicator: Boolean
  * MainCockpit: Boolean
  * MainRemoteControl: Boolean
  * AutoPilot: Boolean
  * CollisionAvoidance: Boolean
  * DockingMode: Boolean
  * CameraList: Int64
  * FlightMode: Int64
  * Direction: Int64
  * SpeedLimit: Single
* **MyObjectBuilder_CryoChamber**
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * ControlThrusters: Boolean
  * ControlWheels: Boolean
  * ControlGyros: Boolean
  * HandBrake: Boolean
  * DampenersOverride: Boolean
  * HorizonIndicator: Boolean
  * MainCockpit: Boolean
  * Content: Int64
  * ScriptForegroundColor: Color
  * ScriptBackgroundColor: Color
  * Font: Int64
  * FontSize: Single
  * FontColor: Color
  * alignment: Int64
  * TextPaddingSlider: Single
  * BackgroundColor: Color
  * ChangeIntervalSlider: Single
  * PreserveAspectRatio: Boolean
* **MyObjectBuilder_OreDetector**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * Range: Single
  * BroadcastUsingAntennas: Boolean
* **MyObjectBuilder_RadioAntenna**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInToolbarConfig: Boolean
  * CustomName: StringBuilder
  * HudText: StringBuilder
  * Radius: Single
  * EnableBroadCast: Boolean
  * ShowShipName: Boolean
* **MyObjectBuilder_ShipGrinder**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * UseConveyor: Boolean
* **MyObjectBuilder_ShipWelder**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * UseConveyor: Boolean
  * helpOthers: Boolean
* **MyObjectBuilder_Projector**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * KeepProjection: Boolean
  * ShowOnlyBuildable: Boolean
  * X: Single
  * Y: Single
  * Z: Single
  * RotX: Single
  * RotY: Single
  * RotZ: Single
  * Scale: Single
  * InstantBuilding: Boolean
  * GetOwnership: Boolean
  * NumberOfProjections: Single
  * NumberOfBlocks: Single
  * Content: Int64
  * ScriptForegroundColor: Color
  * ScriptBackgroundColor: Color
  * Font: Int64
  * FontSize: Single
  * FontColor: Color
  * alignment: Int64
  * TextPaddingSlider: Single
  * BackgroundColor: Color
  * ChangeIntervalSlider: Single
  * PreserveAspectRatio: Boolean
* **MyObjectBuilder_Warhead**
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * DetonationTime: Single
  * Safety: Boolean
* **MyObjectBuilder_ReflectorLight**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * Color: Color
  * Radius: Single
  * Falloff: Single
  * Intensity: Single
  * Offset: Single
  * Blink Interval: Single
  * Blink Lenght: Single
  * Blink Offset: Single
  * RotationSpeed: Single
* **MyObjectBuilder_InteriorLight**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * Color: Color
  * Radius: Single
  * Falloff: Single
  * Intensity: Single
  * Offset: Single
  * Blink Interval: Single
  * Blink Lenght: Single
  * Blink Offset: Single
* **MyObjectBuilder_LargeGatlingTurret**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * Shoot: Boolean
  * Range: Single
  * EnableIdleMovement: Boolean
  * TargetMeteors: Boolean
  * TargetMissiles: Boolean
  * TargetSmallShips: Boolean
  * TargetLargeShips: Boolean
  * TargetCharacters: Boolean
  * TargetStations: Boolean
  * TargetNeutrals: Boolean
  * UseConveyor: Boolean
  * AmountAmmo: Single
* **MyObjectBuilder_LargeMissileTurret**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * Shoot: Boolean
  * Range: Single
  * EnableIdleMovement: Boolean
  * TargetMeteors: Boolean
  * TargetMissiles: Boolean
  * TargetSmallShips: Boolean
  * TargetLargeShips: Boolean
  * TargetCharacters: Boolean
  * TargetStations: Boolean
  * TargetNeutrals: Boolean
  * UseConveyor: Boolean
* **MyObjectBuilder_InteriorTurret**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * Shoot: Boolean
  * Range: Single
  * EnableIdleMovement: Boolean
  * TargetMeteors: Boolean
  * TargetMissiles: Boolean
  * TargetSmallShips: Boolean
  * TargetLargeShips: Boolean
  * TargetCharacters: Boolean
  * TargetStations: Boolean
  * TargetNeutrals: Boolean
  * AmountAmmo: Single
* **MyObjectBuilder_LandingGear**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * Autolock: Boolean
* **MyObjectBuilder_ShipConnector**
  * OnOff: Boolean
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
  * ThrowOut: Boolean
  * CollectAll: Boolean
  * Trading: Boolean
  * AutoUnlockTime: Single
  * Strength: Single
* **MyObjectBuilder_CargoContainer**
  * ShowInTerminal: Boolean
  * ShowInInventory: Boolean
  * ShowInToolbarConfig: Boolean
  * Name: StringBuilder
  * ShowOnHUD: Boolean
