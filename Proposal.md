Solution proposal v2
Using a common messaging class for incoming and outgoing messages is not sensible, as the relevant fields are significantly different, and some parts of the processes are already strongly typed and well designed.

Outgoing messages
The current outgoing message format (from Dealer's GUI through the RFQ Manager to the Gateway Adapters) is as follows:

RFQ Manager uses a strongly typed class, BaseRfqClientResponse and generates a GDR from it - this has 12 fields only, by the looks of it
The GDR is serialized, sent across to the Gateway Adapters and deserialized
The GDR is enriched with product-specific fields from the {{mkv.function.config}}s (up to 42, detailed in ResponsePOCO spreadsheet on this page)
Values are simply copied, with some altered keys (map -> mapName). Other values are introduced from fallback values (and using constants GatewayLoginConfig and TradingBookNumberConfig from _unity.GenericRfq.config
Resulting GDR is then used as basis for the CustomEntry (Ion). Using the same mkv.function.config-file.
Hence, no changes should be made at this stage to the data itself
Our proposed solution would work as follows:

On the RFQ Manager side, use a strongly typed class, OutgoingRfq. This will have about 14-16 fields only
Serialize and deserialize -> now in the GatewayAdapter solution
Read the function (MkvFunctionParameterProvider to determine the market (Bloom/TWB/MAX) and the product type (various Accepts/DealerQuotes)
Create a GDR, by combining the OutgoingRfq fields with the relevant market/product related fields as determined in step 3.
Transform GDR into a RecordEntry (Ion format) as usual
Incoming messages
(1)  (2)  (3) 

Testing the incoming messages
Transform(CustomRecord) - from CustomRecord to GDR/newPOCO
CustomRecordDataTransformer : ITransformer<CustomRecord, GenericDataRecord> --> Transform-method
HandleRecordUpdate(key, transformedObject) - adds key to the GDR/newPOCO
public class CustomRecordKeyProvider : IKeyProvider<CustomRecord> --> GetKey
GenericDataRecordEnricherHandler.Handle(transformedObject)
public class GenericDataRecordEnricherHandler : IHandler<GenericDataRecord> --> Handle
RfqGenericDataRecordNewMessageLifetimeHandler.Handle(transformedAndEnrichedObject)
RfqGenericDataRecordNewMessageLifetimeHandler : IHandler<GenericDataRecord> --> Handle
ObjectToStringTransformer - should work for both GDR and newPOCO, but will eventually be replaced with a Protobuf serializer
GDR to BondRfq
GenericRfqMessageConverter - public BondRfq Convert(GenericDataRecord data)
Class needs a complete rewrite (IncomingRfqToBondRfqConverter ?)
Implementation workflow for incoming messages (proposal)
Design incoming POCO (fields refer to here)
Write unit test cases for related classes in Incoming RFQ message process sequence diagram
Start from (new) CustomRecordDataTransfer
Design protobuf-net class: related classes in Zeus and MDMS
Zeus - https://itbox-svn/svn/CTT/CrederPricer/Zeus/trunk
MDMS - https://itbox-svn/svn/CTT/CrederPricer/Mdms/Service/trunk
Implement and replace a (new) ObjectToStringTransformer
Write unit test cases for related classes in New RFQ process sequence diagram in RFQ Manager
Start from (new) MessageAdapter
Implement new classes
Integration testing for whole incoming RFQ message (strategy and tools?)