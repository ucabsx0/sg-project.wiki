Gateways - 
Incoming RFQ process

Stage 1. Publish XML-serialized IncomingRfq (insert GDR->IncomingRfq transform handler before publishing)

Stage 2. examine IncomingRfq in the rest of incoming RFQ process and replace Protobuf-related handlers simultaneously.

Stage 3. Merge above things

Stage 4. Replace the incoming RFQ process step 1 to transform CustomRecord into IncomingRfq directly


RFQ Manager - Response


Stage 1. serialize XML-OutgoingRfq and send to Gateway Adapter


Stage 2. serialize Protobuf-OutgoingRfq and send to Gateway Adapter


