This page (briefly) describes the XML product database used within HABmin for defining the Z-Wave devices. The database itself is not part of HABmin, but is linked into the Z-Wave binding. Modifications therefore need to be made to the database, and the binding recompiled.

Within Eclipse, the database is shown in the zwave binding in the Project Explorer under a folder called _database_ (see the image below). Within here, there is the _products.xml_ file, which is the master device file, and a number of directories that contain the specific configuration for devices.

![ZWave Product Database](https://raw.github.com/wiki/cdjackson/HABmin/habmin_zwave_database_eclipse.png)

Two types of file are used - the _products_ file, and the _device_ files. Note that HABmin provides a _Product Explorer_ to allow viewing of the database which allows database file content to be checked even without the device. The _Product Explorer_ lists all the configuration parameters, association groups and command classes. Command classes that are not currently supported within openHAB are indicated by a yellow warning indicator.

## Product File
There is a single product file. This provides the top level manufacturer information and links to the individual device files.

Part of the file is shown below. There is a section for each manufacturer, and within this, a section for each product. Products are linked using the _Type_ and _Id_, as well as the _VersionMin_ and _VersionMax_, and this is specified within the _Reference_ tag. Multiple references are allowed for a single product, and this is shown in the Fibaro section. Note that the _Type_ and _Id_ must be specified as hexadecimal values. _VersionMin_ and _VersionMax_ are decimal values. With these specifiers, different config files may be specified for different versions of the device if needed.

```
<?xml version="1.0" encoding="utf-8"?>
<Manufacturers>
	<Manufacturer>
		<Id>0086</Id>
		<Name>Aeon Labs</Name>
		<Product>
			<Reference>
				<Type>0002</Type>
				<Id>0001</Id>
				<VersionMin>0001</VersionMax>
				<VersionMan>0001</VersionMax>
			</Reference>
			<Model>Z-Stick S2</Model>
			<Label lang="en">USB Controller</Label>
			<ConfigFile></ConfigFile>
		</Product>
	</Manufacturer>
	<Manufacturer>
		<Id>010F</Id>
		<Name>Fibaro System</Name>
		<Product>
			<Reference>
				<Type>0100</Type>
				<Id>0104</Id>
			</Reference>
			<Reference>
				<Type>0100</Type>
				<Id>0106</Id>
			</Reference>
			<Reference>
				<Type>0100</Type>
				<Id>0107</Id>
			</Reference>
			<Reference>
				<Type>0100</Type>
				<Id>0109</Id>
			</Reference>
			<Model>FGD211</Model>
			<Label lang="en">Universal Dimmer 500W</Label>
			<ConfigFile>fibaro/fgd211.xml</ConfigFile>
		</Product>
```

## Device File
Individual _device_ files are required for each device. These are linked from the _product_ file using the _ConfigFile_ tag.

The _device_ file consists of a few sections.
* General information
* Command classes supported
* Endpoint information
* Configuration parameters
* Association configuration

### General Information
```
<?xml version="1.0" encoding="utf-8"?>
<Product>
	<Model>FGD211</Model>
	<Label lang="en">Universal Dimmer 500W</Label>
```

### Command Classes
This section lists all the command classes supported by the device.

```
	<CommandClasses>
		<Class><id>0x20</id></Class>
		<Class><id>0x26</id></Class>
		<Class><id>0x27</id></Class>
		<Class><id>0x70</id></Class>
		<Class><id>0x72</id></Class>
		<Class><id>0x73</id></Class>
		<Class><id>0x85</id></Class>
		<Class><id>0x86</id></Class>
		<Class><id>0x8e</id></Class>
	</CommandClasses>
```

### Endpoints
**NOTE:** This is a new addition. It's not currently supported in the existing database - comments appreciated.

The Endpoints section is intended to list all the endpoints supported by the device. It needs to provide information on the command classes supported by the endpoint and the type of sensor(s) supported.

```
	<Endpoints>
		<Endpoint>
			<id>1</id>
			<label lang="en"></label>
			<Class>                 <!-- Multiple classes can be listed for each endpoint  -->
				<id></id>           <!-- Required: Sets command class number               -->
				<parm></parm>       <!-- Optional: Command class setting - eg. sensor type -->
			</Class>
		</Endpoint>
	</Endpoints>
```

### Configuration Parameters
This provides a list of configuration parameters that the device supports.

```
	<Configuration>
		<Parameter>
			<Index>1</Index>
			<Type>list</Type>
			<Default>255</Default>
			<Size>1</Size>
			<Label lang="en">Enable/Disable ALL ON/OFF</Label>
			<Item>
				<Value>0</Value>
				<Label lang="en">ALL ON disabled/ ALL OFF disabled</Label>
			</Item>
			<Item>
				<Value>1</Value>
				<Label lang="en">ALL ON disabled/ ALL OFF active</Label>
			</Item>
			<Item>
				<Value>2</Value>
				<Label lang="en">ALL ON active / ALL OFF disabled</Label>
			</Item>
			<Item>
				<Value>255</Value>
				<Label lang="en">ALL ON active / ALL OFF active</Label>
			</Item>
			<Help lang="en">Activate/Deactive ALL ON/OFF</Help>
		</Parameter>
```

#### Type field
The <Type> field allows the file to specify how the interface can interpret the data. The following values are allowed.
* ```list```. Only values from the ```<Item>``` list may be selected.
* ```multilist```. Only values from the ```<Item>``` list may be selected, however multiple values can be selected at once. The system will add together all the values - this allows bit masks to be specified.
* ```freelist```. Values from the ```<Item>``` list may be selected, or another value can be manually typed in so long as it is between the ```<Minimum>``` and ```<Maximum>``` specified values.
* Any other name in the ```<Type>``` field will be treated as a decimal value and must be between the ```<Minimum>``` and ```<Maximum>``` specified values.

### Association Configuration
This section lists all the association groups supported by the device.
Note the ```<SetToController>true</SetToController>``` tag is intended to tell the system that this should automatically be set to provide reports to the controller.

```
	<Associations>
		<Group>
			<Index>1</Index>
			<Maximum>5</Maximum>
			<Label lang="en">Switch 1</Label>
		</Group>
		<Group>
			<Index>2</Index>
			<Maximum>5</Maximum>
			<Label lang="en">Switch 2</Label>
		</Group>
		<Group>
			<Index>3</Index>
			<Maximum>1</Maximum>
			<Label lang="en">Controller Updates</Label>
			<SetToController>true</SetToController>
		</Group>
	</Associations>
```

## Multi Language Support
The files support multiple languages. Each label, or help message can be duplicated with a language attribute. This is shown below.

```
<Label lang="en">Universal Dimmer 500W</Label>
<Label lang="de">Universal Dimmer 500W in German</Label>
```
