Requirements gathering and project planning
The primary objective is to create a replacement (we call it POCO) for the GenericDataRecord. This would be an object with the necessary fields built in, without the need for weakly typed dictionaries that would store key/value pairs.
This should save resources through several improvements:

Overall size decreased, as key strings don't need to be stored
Reading and writing fields should be quicker, as the system will not need to traverse through lists - The StringValues-dictonary has 27 entries for a new RFQ and more for updates.
Faster messaging as message size is decreased
Potentially safer error handling
A secondary objective is the messaging system used. The shift from Tibco RV messaging (currently in use for receiving messages) to Tibco EMS messaging (messages sent are EMS at the moment), as well as considering the use of Protobuf to reduce the payload quite significantly from the existing XML strings.

Functional requirements
Goal Achieve: Converting between CustomRecord and the new POCO

Given A CustomRecord is received from the Gateway Adapters.
Then The message is converted to the new POCO.
**OR**
Given A message has been deserialized into the new POCO in the GatewayAdapter
Then The new POCO is converted to a CustomRecord.

Goal Achieve: the POCO is serialized to the messaging format and back (deserialized)

Given A POCO has been created in the Gateway Adapters or RFQ Manager
Then The POCO can be serialized and deserialized for messaging.

Goal Achieve: Converting between bondRfq and the new POCO

Given An RFQ message has been deserialized.
Then The deserialized message is converted to a bondRfq.
**OR**
Given A message has been deserialized into the new POCO in the RFQ Manager
Then The new POCO is converted to a bondRfq.

Nonfunctional requirements
Requirement ID	Requirement
R1	The new POCO should contain all the relevant fields from the CustomRecord and bondRfq
R2	The total process of messaging should be under the privacy control
R3	The new POCO should outperform the GenericDataRecord in terms of throughput time and resource use
R4	The message conversion process should be easy to maintain