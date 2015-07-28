Legacy system
The existing system receives RV messages, and converts the serialized XML into bondRfq objects via the GenericDataObject (GDR).

Data types
The system has four data structures/formats relevant to us:

CustomRecord
GenericDataRecord
XML strings within Tibco messages
bondRfq
The conversion process from the Gateway Adapters to the RFQ Manager is as follows:
CustomRecord <=> GenericDataRecord <=> Tibco message (XML) <=> GenericDataRecord <=> bondRfq