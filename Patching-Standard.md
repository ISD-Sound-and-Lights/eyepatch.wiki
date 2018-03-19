A patching standard is just a table of DMX devices that are assigned addresses. These are useful since you can keep track of what addresses your DMX devices need to be assigned to.

## Example

| name          | address | dmxfootprint | 
|---------------|---------|--------------| 
| Dimmer        | 1       | 15           | 
| UltraBar6     | 101     | 12           | 
| MartinRushMH6 | 114     | 14           | 
| MartinRushMH6 | 128     | 14           | 
| MartinRushMH6 | 142     | 14           | 
| MartinRushMH6 | 156     | 14           | 
| Movinghead12  | 170     | 16           | 
| Movinghead12  | 186     | 16           | 
| Dimmer        | 203     | 2            | 
| Dimmer        | 205     | 2            | 
| Dimmer        | 207     | 2            | 
| Dimmer        | 209     | 2            | 
| Dimmer        | 211     | 2            | 

## Class structure
### Public members
* Vector string fixturenames -- Vector containing all the names for fixtures
* Vector int DMXStart -- Vector containing the DMX addresses for fixtures
* Vector int DMXEnd -- Redundant vector containing the DMX addresses that fixtures end at
* Vector int footprint -- Vector containing DMX footprints for fixtures
* Vector bool isblock -- Vector containing Boolean information on whether or not addresses are blocked (default false) 
### Public methods
* void newAllocation(string n, int s, int e, int f, bool i = false) -- appends info to all of above vectors. Used to allocate new fixtures to patching standard

* void listAllDevices() -- Prints out all current allocations

* void erase(int index) -- Deletes elements at index from all above vectors

* void deserialise(ifstream * infile) -- Loads patching standard from csv at infile, just a way to load fixed DMX devices

* void serialise(ofstream * outfile) -- Saves patching standard to csv at outfile, method used to generate final patching standard CSV

