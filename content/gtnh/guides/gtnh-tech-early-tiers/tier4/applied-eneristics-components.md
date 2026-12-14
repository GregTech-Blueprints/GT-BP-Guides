---
date: 2025-12-11
tiers: ['HV']
mods: ['Applied Energistics']
author: "SofiG2658"
pack_version: "[2.7.4;]"
image: ""
---
# Applied Energistics Components

## Cables 
![Cable Images](/public/img/gtnh/guides/gtnh-tech-early-tiers/tier4/applied-energistics-components/me_cables.png)  
Cables are the backbone of the entire AE System.  
There are 3 types, **glass**, **covered** and **smart** cabling. They all connect to each other, provided either their colours match or one of the two is a fluix cable (Fluix cabling works as a universal colour).  
Cables can be prevented from connection to each other either by painting them different colous or using a **Cable Anchor**.

![Cable Connections](/public/img/gtnh/guides/gtnh-tech-early-tiers/tier4/applied-energistics-components/cable_connections.png)

A cable can transfer **8 Channels** (this will be discussed more in the AE networks guide).  
**Covered** and **Smart** cable also have a dense version that can transfer **32 Channels**.  

## Toggle Buses
![Toggle Buses](/public/img/gtnh/guides/gtnh-tech-early-tiers/tier4/applied-energistics-components/toggle_bus.png)  
Toggle Buses are small AE parts that are placed in between two cables.  
They will respond to redstone signals and either allow or block a connection between those cables depending on their type and the signal.
- Normal Toggle Bus: This bus will allow the two cables to connect when it receives a redstone signal.  
- Inverted Toggle Bus: What it says on the name. This will allow the cables to connect until it receives a redstone signal, at which point the two cables are disconnected.

## P2P Tunnels
![P2P](/public/img/gtnh/guides/gtnh-tech-early-tiers/tier4/applied-energistics-components/p2ps.png)  
There are several P2P types but their general function is the same, they will use AE to connect two different points. The way they do this and what they connect depends on the type.  
P2Ps need to be linked into at least a pair to function, some types allow for more than 2 P2Ps to be connected. P2Ps are linked using either a [memory card or an advanced memory card](#p2p-tunnels).  
- ME P2P | One-to-many  
    The most basic but also the most important of them all. This P2P will link the input side to all the output sides allowing AE channels through. All of the channels connected to the ouput sides will be merged into the input.
- Fluid P2P | One-to-many

## AE Controller
![Controller](/public/img/gtnh/guides/gtnh-tech-early-tiers/tier4/applied-energistics-components/me_controllers.png)  
If the cables are the backbone, controllers are the core of a network.  
For any network with more than 8 devices, you will need a controller.  **A single network cannot have more than one controller**  
A controller can provide **32 channels** per face, meaning you need dense cable (or [P2Ps](#p2p-tunnels)) to fully utilize each face.  
Controllers will store a small amount of power and can be plugged directly with Gregtech cables to power the network, removing the need for an [Energy Acceptor](#energy-acceptor).  
Controllers can also link together to form a multiblock structure, increasing the maximum number of channels your network has access to. This multiblock has a maximum size of 7x7x7, and one slightly odd restriction, you cannot have one controller block make 2 connections along the same axis more than once.  
**- Allowed**  
![Allowed Controller Structure](/public/img/gtnh/guides/gtnh-tech-early-tiers/tier4/applied-energistics-components/controller_allowed.png)  
**- Not Allowed**  
![Not Allowed Controller Structure](/public/img/gtnh/guides/gtnh-tech-early-tiers/tier4/applied-energistics-components/controller_not_allowed.png)  
If you dont get this restriction, don't worry, it is irrelevant for all except for the most min-max controllers, none of which are required to complete the pack, a 7x7x7 frame of a cube (first image) will likely last you all the way through the pack and if that is not enough, just fill the cube's faces rows at a time, leaving one row blank in between every 2 rows (second image).  

**First example**
![Controller 1](/public/img/gtnh/guides/gtnh-tech-early-tiers/tier4/applied-energistics-components/basic_controller_1.png)  

**Second example**
![Controller 2](/public/img/gtnh/guides/gtnh-tech-early-tiers/tier4/applied-energistics-components/basic_controller_2.png)

## Energy Acceptor
![Energy Acceptor](/public/img/gtnh/guides/gtnh-tech-early-tiers/tier4/applied-energistics-components/energy_acceptor.png)  
The energy acceptor allows you to power your network without needing to connect power directly to the controller, this is usefull for networks with no controller or to make multiple power inlets for one network.  
You can have multiple acceptors in the same network and they do not need a channel to function.   

## Energy Cells
![Energy Cells](/public/img/gtnh/guides/gtnh-tech-early-tiers/tier4/applied-energistics-components/energy_cells.png)  
Energy Cells add extra power capacity to your network.  
This is important because certain actions your network performs consume power, like putting in items or taking them out, or an autocraft outputting items from an interface.  
Extra energy capacity also allows you to sustain fluctuations in power input for longer, if your power generation stops for a moment.  

## ME Drive / ME Chest
![Me Drive and Chest](/public/img/gtnh/guides/gtnh-tech-early-tiers/tier4/applied-energistics-components/me_drive_and_chest.png)  
Some of the most important components of a network, the ME Drive and ME Chest are where you put your storage cells to allow your network to store items. Any items/fluids/essentia stored inside these will be made available to the entire network.   
An ME Drive can hold 10 cells of any type. An ME Chest can only hold one cell but it allows you to inspect the contents of the network without a separate terminal. NOTE: The ME Chest shows the contents of the entire network, not just of the cell it holds, don't be confused if you see fluids in a ME Chest with an Item cell, that just means the fluids are stored elsewhere.

## Storage Cells
![Storage Cells](/public/img/gtnh/guides/gtnh-tech-early-tiers/tier4/applied-energistics-components/item_storage_cells.png)  
Storage Cells come in three types: **item**, **fluid** and **essentia**, each storing the respective thing.  
Cells can have their contents filtered, meaning only things matching the filter can be put inside the cell. For more information look in [Cell Workbench](#cell-workbench).  
Cells have 2 restrictions: 
- Capacity (Bytes): This determines how much stuff you can store inside the cell. This is the capacity indicated in the name of the cell (**16K ME Storage Cell**).
- Types (Types): This determines how many different things a cell can hold. Item cells have a default capacity of 63 types, Multi-Fluid Cells can hold 5 types and Fluid Storage Cells can hold 1 fluid type. Essentia Cells are special and each capacity can hold a different amount of types.  
The actual quantity of something the cells can store will vary a lot, some cells use more bytes/individual type than others. Check the questbook if you want to know the exact numbers.


### Special Cells
On top of the normal storage cells there a few special ones worth mentioning  

-  Void Cells: They come in Item and Fluid form (For essentia voiding look up either "Void Jar" or "Oblivion Jar" in NEI). They will simply delete any item stored inside. This is good for handling stuff like overflow and is more performance efficient than a storage bus on a trash can.  
![Void Cells](/public/img/gtnh/guides/gtnh-tech-early-tiers/tier4/applied-energistics-components/void_cells.png)  
- Block Storage Cells: These special cells are available to craft as soon as you unlock AE and they store a lot more items than a normal 1k cell can, at the cost of only being able to store one type of items (like a drawer). They are very useful for resources you know you will use a lot and/or want to passive. Its useful to filter these cells so they only accept the items you want them too, look in [Cell Workbench](#cell-workbench) to learn how to do that.

## Cell Workbench
![Cell Workbench](/public/img/gtnh/guides/gtnh-tech-early-tiers/tier4/applied-energistics-components/cell_workbenches.png)  
The Cell Workbench is used to configure fluid and item Storage Sells.  
By placing a storage cell in the top right slot, you will be able to configure it by placing items for Item Cells and cells with the respective fluid for Fluid Cells in the middle area.  

![Workbench UI](/public/img/gtnh/guides/gtnh-tech-early-tiers/tier4/applied-energistics-components/cell_workbenche_ui.png)

The slots on the right are for cards to be put in, modifying the behaviour of the cell. Currently, storage cells can accept the following cards:
- [Equal Distribution Card](#)
- [Fuzzy Card](#)
- [Inverter Card](#)
- [Oredictionary Filter Card](#)
- [Sticky Card](#)
- [Overflow Void Card](#)

The icons on the left do the following
- X icon: This will clear all currently set filters for the cell
- Gear icon: This will filter the cell to anything that is currently stored inside it
- Disk icon: This will toggle the Workench's remember mode on or off. When remember mode is on, any currently set filters will remain in the workbench even after the cell is removed, allowing you to quickly set filters for a lot of cells at once.  

Lastly, the icon next to the cell slot is for the limiting interface. This allows you to set a limit and/or number of items the cell can store.  

![Item Cell Limit UI](/public/img/gtnh/guides/gtnh-tech-early-tiers/tier4/applied-energistics-components/cell_workbenche_set_limit_ui.png) ![Fluid Cell Limit UI](/public/img/gtnh/guides/gtnh-tech-early-tiers/tier4/applied-energistics-components/cell_workbenche_set_fluid_limit_ui.png)


## Interfaces 
![Interfaces](/public/img/gtnh/guides/gtnh-tech-early-tiers/tier4/applied-energistics-components/me_interfaces.png)  
Interfaces serve several functions in an AE network. They come in 2 formats, the full-block version and the face version. The former is good for having several different other parts interacting with one interface to both save channels and make some setups cleaner. The latter is more easily hidden away and can also be very nice when making compact setups, while also making how a setup works more clear since it you can only interact with one of its faces.  
There are also two types of interfaces, the normal one, which only works for items, and the Dual Interface, which works for both items and fluids.  

Now onto what interfaces can do, better get familiar with this screen, you'll be seeing it a lot.

![Interface UI](/public/img/gtnh/guides/gtnh-tech-early-tiers/tier4/applied-energistics-components/interface_ui.png)

## Interface functions
### Stocking items
By encoding items into slots **(1)** you can have the interface stock those items localy, allowing you to pull them out using non-AE item transfer methods like GT Item Pipes or EnderIO conduits. 
### Injesting items
You can also pipe items (and fluids in the case of dual interfaces) into the interface to have them be inserted into your AE network directly.  
### Exposing network contents
Interfaces can expose the contents of their network to other networks. A [Storage Bus]() pointed at an interface will read all of the contents of the interface's network, if the interface isn't stocking any items as described in point 1, or, if you do stock items in the interface it will expose only those items.
### Autocrafting
They allow you to autocraft items by putting Encoded Patterns in the slots **(2)**. The ammount of slots for encoded patterns can be increased by inserting Capacity Expansion Cards into slots **(3)**. If you want to use patterns with fluids in them, you will need a dual interface, a normal interface will simply output the fluids as an item called Fluid Packet. If you do this by mistake and want your fluid back, simply connect a [Fluid Packet Decoder]() to your network and place the packet item inside.

**(4) - Blocking Mode toggle**: This button toggles blocking mode ON/OFF
**(5) - Blocking mode behavior toggle**: Blocking mode has two ways it can behave. The default will stop any recipe from being inserted into the target inventory if that inventory contains any items. Smart blocking mode will still block recipes from being inserted into an inventory unless the items from the recipe match the contents of that inventory, allowing you to continuously craft the same recipe multiple times.  
**Note**: Becareful using smart blocking mode for automating Advanced Assembly Lines (AAL), as their unique way of consuming items can cause problems with some recipes. Ideally you just keep smart blocking mode off when automating AALs.

**(6) - Interface Terminal Visibility**: This will make the interface invisible on the [Interface Terminal](). Useful when you want an interface for something other than autocrafting to not clog the Interface Terminal.

**(7) - Insertion Mode**: This changes how the interface inserts items into the target inventory.
- Default: Will insert items trying from the first slot to the last on the target inventory, merging stacks as it can.
- Prefer Empty Slots: Same as the one before except it will try to insert into empty slots first, even if a matching incomplete item stack is present in the inventory.
- Emnpty Slots only: This will only insert items into empty slots, even if merging was possible it will not do it.

**(8) - Double Patterns**: This automatically multiplies the inputs and outputs of all patterns in ther interface by 2. Hold shift to multiply by 8 instead and right-click to divide instead. Useful for bulk upgrading patterns, although you should keep the size of the target inventory in mind when using this feature.

**(9) - Allow Pattern Optimization**:



## Molecular Assembler 

## Large Molecular Assembler

## Crafting Storages

## Co-Processors



## Formation and Annihilation Planes

## Import / Export Buses

## Level Emitters

## Matter Condenser



## IO Port

## Security Terminal

## Wireless Access Point



## P2P Interfaces

## Pattern Optimizer

## Storage Monitors

## Terminals


## Fluid Discretizer

## Fluid Packet Decoder


## Memory Cards
!TODO! Other tools