DMXDevice is a device that you don't have a fixed adress for that you want this utility to allocate adress for

## Example

Name: MartinRush12
Quantity: 5
Footprint: 8

## Class Structure
### Public members
* int footprint -- variable containing footprint for device
* string name -- variable containing name of DMX device
* int quantity -- variable containing amount of DMX devices needing to be allocated

### Public methods
* DMXDevice() -- Overloaded constructor thats called when information for new DMX device is unkown

* DMXDevice(int f, string n, int q) -- Overloaded constructor thats called when knowledge of parameters are known

* void serialise(ofstream* out) -- Function that saves public members to file at out. Format is icsv which is like CSV but with four commas instead of one (invented by me)

* void deserialise(string in) -- Function that loads fixture data from serialised icsv file

* void printinfo() -- Function that prints information for this DMX device