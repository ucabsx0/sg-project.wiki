Protobuf
Protobuf would go in to replace the XML strings used in the messaging process. This would mean that Protobuf serializers and deserializers would need to be put in place within the RFQ manager and the gateway adapters if our system is to use Protobuf serialization for sending and receiving messages, respectively.

Useful reading:

Google Developers - Protobuf - Starting point for understanding what Protobuf is and does
protobuf-net - The NuGet package is currently included in the project
protobuf-net tutorial - One unofficial but very helpful tutorial for protobuf-net
The benefits in using Protobuf are significantly smaller payloads and improved flexibility from xml strings. Protobuf supports optional and default values, which can be very helpful when dealing with responses and updates to existing RFQs.