[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Data collectors

The data collectors have only one task. They should collect and provide data. So that the graphics can retrieve it. The "DataAccessor" serves as an interface between data collector and graphics. A data collector implements one or more of these interfaces, which can then be selected by the graphic. This was also explained in the description of the [Graphics](https://github.com/dmorigin/se_mod_vis/wiki/Graphics). In this context I would like to go into this in more detail here.

### Access to the data

The DataAccessor is the interface between graphics and data collectors. It is kept very simple. All data is reduced to the most essential.
```csharp
public abstract class DataAccessor
{
	public struct ListContainer
	{
		public string name;
		public ValueType min;
		public ValueType max;
		public double indicator;
		public ValueType value;
		public MyItemType type;
	}

	public abstract double indicator();
	public abstract ValueType value();
	public abstract ValueType min();
	public abstract ValueType max();
	public abstract void list(out List<ListContainer> container, Func<ListContainer, bool> filter = null);
}
```
So we only have the data in the form of a name, the lowest "min" and highest "max" value, the current value "value" and a relative indication, the indicator "indicator". Which can assume a value between -1.0 and +1.0. Where 0.0 or -1.0 corresponds to the minimum value and 1.0 to the maximum value. With "list" you can get a list of all blocks.

With the help of this basic information all graphics can display the data. Which implementations are available depends on which data collector you have selected. The interface is selected by configuring the graphic itself. In the section [Graphics](https://github.com/dmorigin/se_mod_vis/wiki/Graphics) there were some examples.

The interfaces listed below are shared by all data collectors equally, i.e. no matter which one is selected, they can be used with them.

Interfaces:
* **on**: Indicates whether a block is ready for operation and switched on. If it is, the indicator is 1, otherwise 0.
* **off**: Indicates whether a block is neither ready for operation nor switched on. If it is, the indicator is 1, otherwise 0.
* **funcational**: Specifies whether a block is functional or not. If it is, the indicator is 1, otherwise 0. Available from v0.43b.

To illustrate the whole thing once again, here are a few more examples:
```
# Check the fill rate of your inventory
graphic:bar:capacity
check:inventory

# Check the fill rate of your reactors
graphic:list:fuel
check:reactor

graphic:text:on
check:battery
text:Batteries on %on%

# Check the power usage of your reactors
graphic:icon:using
check:reactor
icon:IconEnergy
gradient:0.0:0,255,0
gradient:0.9:255,0,0
```

## Variables

In addition to the above interface, there is also a second method for accessing data. This method is in text form and is mainly used by [Grafik Text](https://github.com/dmorigin/se_mod_vis/wiki/Grafik-Text). Each data collector implements its own variables. However, there are variables which are all shared. These are the following:

* **blockcount**: Outputs the number of blocks that are monitored.
* **blockname**: Returns the name of the block being monitored. If it is a group, the group name is returned.
* **isgroup**: Returns "true" as value if a group is monitored. Otherwise "false".
* **on**: Outputs the number of blocks that are ready for operation and switched on.
* **off**: Outputs the number of blocks that are neither functional nor switched on.
* **onratio**: Indicates in percent how many blocks are ready for operation and switched on.
* **offratio**: Indicates in percent which blocks are neither operational nor switched on.
* **functional**: Specifies the number of blocks that are functional. Available from v0.43b.
* **functionalratio**: Indicates in percent how many blocks are functional. Available from v0.43b.
* **gridname**: Returns the custom name of the reference grid. Available from 0.43d.

## The data collectors

The data collectors are the second part of the actual job for displaying the data. Their task is to collect the data of the blocks assigned to them, break it down and make it available via the interface. There are different data collectors for the different blocks and tasks. A data collector is selected via the respective graphic. At this point I would like to go into more detail about the configuration.

```
Syntax: check:name:blockname:group:(optional values)+

name     : string
blockname: string
group    : bool
```
With the first parameter "name" the collector is selected. With the second and third parameter certain blocks can be selected. Either an individual or a group. In smaller grids with few blocks, filtering is not mandatory here. However, if you have a larger installation, it is recommended to group them and give the group to the data collector.

***
### Hydrogen and oxygen tanks
Name: **hydrogen, oxygen**

Interfaces:
* **capacity**: Gives access to the filling level of the hydrogen tanks.
* **stockpile**: Gives access to the number of tanks that are set to stock.

Variables:
* **capacity**: Specifies the capacity in litres.
* **fillratio**: Specifies the fill level in percent.
* **fillvalue**: Specifies the fill level in liters.
* **stockpile**: Indicates the number that are set to stock.

***
### Fan
Name: **airvent**

Interfaces:
* **oxygenlevel**: Gives access to the atmosphere data.
* **pressurizeable**: Gives access to data if the rooms can be ventilated.

Variables:
* **pressurizeable**: Gives access to the number of fans that can ventilate your room.
* **oxygenlevel**: Indicates in percent how good the atmospheric level is.

***
### Power producers
Name: **powerproducer, solar, windturbine, reactor, generator**

The batteries are normally also included. However, since they are also an energy storage device, there is a separate data collector for them. The data collector ```powerproducer``` looks for all blocks that can generate or release electrical energy. The other three limit it to the corresponding category.

Interfaces:
* **usage**: Gives access to the load data of the generators.
* **fuel**: Only available with **generator** and **reactor**! Indicates the amount of fuel stored in the generator itself.

Variables:
* **usage**: Specifies in percent how heavy the load is.
* **maxoutput**: Specifies maximum output in watts.
* **currentoutput**: Specifies current output in watts.
* **maxfuel**: Only available with **generator** and **reactor**! Indicates the maximum amount of fuel stored.
* **currentfuel**: Only available with **generator** and **reactor**! Indicates the current amount of stored fuel.
* **fuelratio**: Only available with **generator** and **reactor**! Indicates the amount of fuel in percent.

***
### Batteries
Name: **battery**

Batteries are also energy producers. Therefore they have all the interfaces and variables that the energy producers have. However, they are listed separately because they are also energy storage devices. So they also have a capacity like in oxygen tank and a load value. In the utilization data there is a negative and a positive value. When the value is negative, the batteries give off energy. If the value is positive, they are charged.

Interfaces:
* **capacity**: Gives access to memory data.
* **inout**: Gives access to the load data.
* **usage**: Gives access to the load data.
* **charging**: Gives access to the charging data.

Variables:
* **powerleft**: Specifies in percent how much energy is still stored.
* **powerstoring**: Specifies how much energy is currently being stored as a percentage.
* **maxinput**: Indicates in watts the maximum amount of energy that can be charged.
* **maxcapacity**: Specifies maximum amount of energy that can be stored in watt-hours.
* **currentinput**: Specifies how much energy is currently being stored in watts.
* **currentcapacity**: Indicates how much power is currently being stored in watt-hours.
* **maxoutput**: Specifies maximum output in watts.
* **currentoutput**: Specifies current output in watts.
* **usage**: Specifies in percent how heavy the load is.

***
### Inventory
Name: **inventory**, **cargo**

The data collector for the inventory tries to collect all data of an inventory. If no further data is provided, every possible item in every possible inventory is observed. It is therefore strongly recommended to give the data collector further information. When to give more information depends on the number of inventories. The problem is that many blocks have an inventory. Therefore a good grouping can be sufficient here.

With version 0.53 there is the additional possibility to limit the blocks which should be considered. By specifying ```cargo``` instead of ```inventory``` only the containers are automatically taken into account instead of any blocks that have an inventory.

The inventory allows further values for the "check" configuration. You can set filters based on the item types and specify a quantity for each item. This indicates the maximum number of pieces you want to have of the respective item. The syntax for the extension of the "check" configuration looks as follows:
```
Syntax: check:name:blockname:group:(maxamount|(itemtype:(maxamount)))

name     : string
blockname: string
group    : bool
maxamount: int
itemtype : string
```
If a number is specified after the "group" parameter, it is taken as the default value for determining the maximum quantity of all items. However, before this is done, a check is made whether there is a separate value for a single item or its group. After that comes a list of all items you want to query. This is specified with the parameter "itemtype". What the ItemTypes are, you can read [here](https://github.com/dmorigin/se_mod_vis/wiki/SE-ItemTypes). For some ItemTypes there is an abbreviation to simplify the handling. The following abbreviations exist: **ammo, component, handtool, ore, ingot, consumable, ice, uranium**. If an ItemType specification is followed by a number as the next parameter, this number will be used as the maximum quantity specification for this item or group. A few examples:
```
# List all ammo
graphic:list:items
check:inventory:::ammo

# List all components and handtools
graphic:list:items
check:inventory:::component:handtool

# Override the default max amount
graphic:list:items
check:inventory:::ore:500000:Ore/Ice:1000000

# Override the fallback for max amount
graphic:list:items
check:inventory:::30000:component
```

_**Notice:**_
Starting with version 0.42 the prefix ```MyObjectBuilder_``` is no longer necessary!

Variables:
* **maxitems**: Maximum possible number of items in total.
* **currentitems**: Current quantity of items in total.
* **itemratio**: Current quantity of items as a percentage.
* **maxvolume**: Maximum volume in total as liters.
* **currentvolume**: Current volume used in total as liters.
* **volumeratio**: Current volume used in total as a percentage value.
* **inventories**: Amount of inventories. Available from v0.45b-rc3.
* **itemtypes**: Amount of used filters. Available from v0.45b-rc3.

Interfaces:
* **capacity**: Allows access to the inventory level.
* **items**: Allows access to the list of items in the inventories.

***
### Jump drive
Name: **jumpdrive**

Gather information on the jump drives. It records the state of charge and the status.

Variables:
* **maxcapacity**: Maximum possible amount of energy in Wh.
* **currentcapacity**: Current state of charge in Wh.
* **capacityratio**: State of charge in percent.
* **amountcharging**: Number of jump drives currently charging.
* **amountjumping**: number of jump drives currently executing a jump.
* **amountready**: Number of jump drives ready to jump.

Interfaces:
* **capacity**: Allows access to stored energy
* **ready**: Allows access to the status

***
### Landing gear
Name: **landinggear**

Determines the status of the landing gear. There are 3 states. Locked, can be locked and not locked. If a trolley is locked, its value is 1. If it can be locked, its value is 0.5. If it is not locked, its value is 0.

Variables:
* **locked**: Specifies the number of landing gears that are locked.
* **unlocked**: Specifies the number of landing gears that are not locked.
* **ratio**: Indicates in percent how many landing gears are locked.

Interfaces:
* **status**: Allows access to status.

***
### Connector
Name: **connector**

Determines the status of the connectors. A connector can have 3 states. Unconnected, Connected and Connectable. A value is assigned to the respective states. Connected has the value 1.0, Connectable has the value 0.5 and Disconnected has the value 0.0.

Variables:
* **connected**: Specifies how many connectors are connected.
* **unconnected**: Indicates how many connectors are not connected.
* **connectable**: **connectable**: Indicates how many connectors can connect.

_**Note**_:
The variable ```disconnected``` has been renamed to ```unconnected``` in version 0.52.

Interfaces:
* **status**: Gives access to status of connectors.
* **connected**: Available from v0.52. Gives access to the number of connectors that are connected.
* **unconnected**: Available from v0.52. Gives access to the number of connectors that aren't connected.

***
### Production units
Name: **production, assembler, refinery**.

Their orders can be monitored via the production units. **production** is a general version. Whereas **assembler** and **refinery** are more special.

Variables:
* **maxamount**: Specifies the maximum number of jobs.
* **currentamount**: Specifies the number of open orders.
* **ratio**: Specifies the percentage of jobs that are still open.

Interfaces:
* **items**: Gives access to the individual items of the orders.
* **overview**: Gives access to the status of individual production units.

***
### Pistons
Name: **piston**

Monitors the status of the pistons. If several pistons are monitored at the same time, the ranges and position data are summed up and not averaged.

Variables:
* **minpos**: Specifies, in meters, the minimum range that can be retracted.
* **maxpos**: Specifies, in meters, the maximum range that can be extended.
* **currentpos**: Specifies, in meters, the current value that the piston is extended.
* **ratiopos**: Specify, in percent, the current value that the piston has extended.
* **extending**: Specifies, in meters, the number of pistons currently being extended.
* **retracting**: Specifies the number of pistons being retracted.

Interfaces:
* **position**: Gives access to the position data of the pistons.
* **extending**: Gives access to the data of the pistons if they are currently being extended.
* **retracting**: Gives access to the data of the pistons if they are currently being retracting.

***
### Ship controller
Name : **shipcontroller**

Available from version 0.42. Various information about the ship can be queried via the ship controller. If a group has been specified, the system checks if one of the controllers is occupied by a person or if it has been marked as main station. This person is then selected as reference.

***
_**Note:**_
Please note that this implementation is still in beta stage. Especially the calculation of the mass of the ship still has problems, because the API function does not work correctly. Also there is no possibility to query the maximum airspeed. If you use a speed mod you can set the maximum speed with [this](https://github.com/dmorigin/se_mod_vis/wiki/System-configuration#maximum-speed) configuration.
***

Variables:
* **maxspeed**: Stores the maximum speed in m/s.
* **currentspeed**: Stores the current speed in m/s.
* **speedratio**: Saves the current speed as a percentage.
* **shipmass**: Saves the mass of the ship without inventory.
* **totalmass**: Saves the mass of the ship including inventory.
* **inventorymass**: Saves the mass of the inventory.
* **massratio**: Stores a relative value between the mass of the ship with and without inventory.
* **pgravity**: Stores the gravity through planets.
* **gravity**: Stores the gravity through generator.

Interfaces:
* **speed**: Gives access to velocity readings.
* **gravity**: Gives access to ship's weight data.

***
### Thrusters
Name     : **thruster**

The data collector is available from version 0.44. With it the status of the engines can be queried. If several engines are listed, the thrust is always listed as a sum. This applies to the current thrust as well as the maximum. Please note that ion engines within an atmosphere are limited. Therefore only the Effective Thrust is taken. This does not apply if the automatic thrust control is overwritten.

To make the selection of the engines easier there are several filters which can be added to the configuration ```check```. But for these filters to work, a reference is necessary. Therefore the name of a cockpit can be specified. If no cockpit is specified, the main cockpit is searched automatically. If no cockpit is available, the cockpit which is currently under control of a player will be used.

It is recommended to either specify a main cockpit or to enter the name of a cockpit. The search for the corresponding cockpit is done in the construction of the data collector. Which usually takes place only every 30sec. This cockpit is used to determine where the front and back of the ship is.

```
Syntax: check:name:blockname:group:reference(optional):filter+

name     : string
blockname: string
group    : bool
reference: string
filter   : lift|lower|break|accelerate|left|right|ion|atmos|hydrogen
```

The parameter ```reference``` is optional and can alternatively be used to define a main cockpit. The name of the cockpit, if used, is always expected as the first additional parameter. After that the filters follow. The filters are divided into two categories. First the type of engine ```ion,atmos,hydrogen```. The second category describes the direction in which the engines move the ship ```lift,lower,break,accelerate,left,right```. *Not* but in the direction they are looking.

Examples:
```
# All Thrusters with named cockpit
graphic:bar:thrust
check:::Main Cockpit

# Select only break thrusters with named cockpit
graphic:icon:on
check:::Main Cockpit:break

# Select only break thrusters using active main cockpit
graphic:icon:on
check:::break

# Select only thrusters for lift off
graphic:icon:on
check:::Main Cockpit:lift:hydrogen:atmos

# Select all ion thrusters
graphic:icon:on
check:::ion
```

Variables:
* **currentthrust** Specifies the current thrust in Newton.
* **maxthrust**: Specifies the maximum thrust in Newton.
* **thrustrustrate**: Specifies the current thrust in percent.
* **currentoverride**: Specifies the current manual thrust in Newton.
* **maxoverride**: Specifies the maximum manual thrust in Newton.
* **overriderate**: Specifies the current manual thrust in percent.
* **maxaccel**: Available from v0.52d. Specifies the maximum acceleration in m/s².
* **curraccel**: Available from v0.52d. Specifies the current acceleration in m/s².

Interfaces:
* **thrust**: Allows access to the automatic thrust control.
* **override**: Allows access to the manual thrust control.

***
### Properties
Name     : **property**

The data collector is available from version 0.50. This is a general data collector which can be used to read out the properties of a block. All properties that have either a boolean or numerical value are supported. Strings are not supported. All blocks are checked for the property. Blocks that do not support this property are ignored.

A small example:
```
graphic:list:value
check:property:::OnOff
replace:0.0:Offline
replace:1.0:Online
```
In the example, a list of all blocks is output and a check is made whether they are switched on or off. The property ```OnOff``` is used for this. Which properties are available depends on the respective block. You can find out more [here](https://github.com/dmorigin/se_mod_vis/wiki/List-of-properties). In SE blocks have properties and actions. There is a difference between both. Only the properties can be queried. But not the possible actions.

Interfaces:
* **value**: Allows access to the values of the property.

***
### On / Off
Name     : **onoff**

This data collector is a variation of the data collector ```Properties```. It uses the full implementation, but sets the ```OnOff``` property automatically.

```
graphic:list:on
check:onoff
replace:0.0:Offline
replace:1.0:Online
```

[Home](https://github.com/dmorigin/se_mod_vis/wiki) > [Documentation](https://github.com/dmorigin/se_mod_vis/wiki/Documentation) > Data collectors