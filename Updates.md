23/07/2015 update:

The incoming message process is done in terms of individual classes and the corresponding unit tests, with the RFQ Manager-side tested in terms of converting IncomingRfq-objects to BondRfq-objects. As of right now, we do not have access to edit the GatewayAdapters, and as such cannot test our work as a whole.

In the meantime, the focus is on the outgoing messages (presumably to be named OutgoingRfq), and making sure we understand the process to a detailed enough level to make a clear plan. This would allow the same rounds of creating unit tests and individual classes before getting to editing the unity configs and starting integration tests.

Incoming messages status:

RFQ Manager receiving a GDR, deserialized, converted to IncomingRfq and then to BondRfq tested
GatewayAdapter converting a GDR to an IncomingRfq prior to sending Tibco message to RFQ Manager, and RFQ Manager correspondingly receiving an IncomingRfq written (unity) and unit tested, but not tested in runtime
GatewayAdapter converting a GDR to an IncomingRfq directly after receiving a CustomRecord written (unity) and unit tested, but not tested in runtime
24/07/2015 update:

An initial version of OutgoingRfq has been committed, to allow referencing and the writing of tests and classes in other solutions, without having to do it blindly. Some progress on OutgoingRfqFunctionToMarketFunctionTransformer, mainly with regards to testing the original class, and preparing the unit tests for the replacing class and an initial setup of the replacement class itself.

The plan for outgoing messages is fairly complete, with a clear plan on both the RFQ Manager side (Youshu), as well as GatewayAdapters (Matti).

28/07/2015 update:

Class files have largely been finished, and unity configs edited to deal with a new message in and out of the system. Today's work revolves around finalising everything and getting a clear picture of the unity configs to ensure that when we move onto the testing phase we are aware of all the relevant changes and can keep track of them efficiently.
For Tradeweb, this means changing the _unity.GenericRfq.config.xml in both Configuration\ and MarketConfiguration\Tradeweb\, covering new, udpate, closed and response messages, as well as covering the RFQ Manager side in terms of messages received.
Things to work out next are how to deal with the half-changed system, in that we should be able to still use GDR's for other gateways.

29/07/2015 update:

-Configs committed to a stage where the RFQ manager does not use GDR's
-The messaging format at the moment is XML, but the objects are IncomingRfq/OutgoingRfq as opposed to GenericDataRecord.

Once this is tested and we are happy with the progress, two things can happen roughly simultaneously
1) Extend the use of the IncomingRfq/OutgoingRfq in the GatewayAdapters, as close to the Ion bus as possible.
2) Shift to Protobuf-messaging, as the message handlers are now independent of the rest of the work

[back to top]
