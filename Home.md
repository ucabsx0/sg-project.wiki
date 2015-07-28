Welcome to the sg-project wiki!
Project Aim
We are working between the Gateway adapters and the RFQ Manager, where incoming and outgoing RFQs are transported via Tibco RV messages. The process for a one-way message is as follows:

New RFQ received from the ION bus, in the form of a CustomRecord
CustomRecord Transformed into a GefnericDataRecord
GenericDataRecord serialized into an xml-string and added to a Tibco message
Tibco (RV) message sent across to the RFQ Manager
Message deserialized into a GenericDataRecord
GenericDataRecord converted into a bondRfq
bondRfq enriched with message routing and market information
bondRfq serialized into an XML string for a Tibco (EMS) message and sent further
Note: The system uses 'transformer', 'adapter' and 'converter' interchangeably at times, but in most cases 'adapter' refers to serializing while 'transform' and 'convert' refer to object-to-object conversions. Gateway Adapters typically use 'transform' while the RFQ Manager uses 'convert'.

Our primary focus is on replacing the weakly typed GenericDataRecord with a strongly typed object (POCO). As such, we need to create the relevant converters and serializers.
Two secondary objectives are:

Use the Protobuf-format rather than XML strings for messaging
Shift from RV to EMS messaging
The end goal is to put in place a solution that is faster and more lightweight than the existing process, without compromising the flexibility/robustness of the GDR.