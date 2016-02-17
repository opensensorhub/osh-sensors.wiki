### Proposed service structure to exchange SWE metadata and data streams to/from BT LE devices using the GATT protocol

#### Sensor Information Service

This service allows access to sensor level metadata defined by the OGC SensorML standard.

It extends [Device Information Service](https://developer.bluetooth.org/gatt/services/Pages/ServiceViewer.aspx?u=org.bluetooth.service.device_information.xml) and adds the following characteristics:

##### Measurement Service Handle(s)
Reference to one or more measurement services associated to this sensor

##### Command Service Handle(s)
Reference to one or more command services allowing to send commands to the sensor


#### Generic Measurement Service

##### Generic Measurement Characteristic

Reuse existing descriptors (already defined by Bluetooth SIG):
* Characteristic User Description
* ValidRange 
* Number of Digitals
* Characteristic Presentation Format

Define new descriptors:

| Descriptor Name    | Format        | Comment                               |
| ------------------ |:-------------:|---------------------------------------|
| Label              | string        | Human readable label |
| Definition Code    | int32         | Code is defined in registry and maps to a full URI |
| Unit of Measure    | string        | UCUM Code |