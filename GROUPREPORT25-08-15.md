
UCL

	FSE

Sheng XU
Youshu Liu


[GS99: The MSc SSE/FSE Group Project]

 Société Générale Real-Time Data Distribution Engine Project

 

Contents




Project Context and Objectives	2
Potential approaches & related work	3
Solution	3
Evaluation	4
Impact for client and other stakeholders	4
Interesting lessons for other software engineers	6




















1.	Project Context and Objectives


The project aim is to replace a legacy system of the existing dealing app to provide better services dealing with messages and data transmissions within banks and markets. In the bond market, trades are dealing by the request of quotation. A request for quotation (RFQ) is a standard business process whose purpose is to invite suppliers into a bidding process to bid on specific products or services. 
An RFQ typically involves more than the price per item. Information like payment terms, quality level per item or contract length are possible to be requested during the bidding process. To receive correct quotes, RFQs often include the specifications of the items/services to make sure all the suppliers are bidding on the same item/service. Logically, the more detailed the specifications, the more accurate the quote will be and comparable to the other suppliers. Another reason for being detailed in sending out an RFQ is that the specifications could be used as legal binding documentation for the suppliers.
RFQs are best suited to products and services that are as standardised and as commoditised as possible, as this makes each supplier's quote comparable. In practice, many businesses use an RFQ where an RFT or RFI would be more appropriate. 
An RFQ allows different contractors to provide a quotation, among which the best will be selected. It also makes the potential for competitive bidding a lot higher, since the suppliers could be quite certain that they are not the only ones bidding for the products.
The protect is 


Typically, an external trader would request a quote from a number of dealers at various institutions, in order to gauge an understanding of the spread and the depth of the market, and then make a decision to trade based on the (temporarily) binding quotes. We are interested in the data object that contains one of these messages, a request for quotation (RFQ), and the project revolves around the information exchange between the market and the bank’s dealers.



























The main goal is to replace the object that is used to transfer the quotation data between the market gateways and the RFQ manager. The market gateways are provided by a 3rd party software vendor, and facilitate information exchange between the live markets and the bank’s internal systems. The RFQ manager is the bank’s own component, which coordinates information flow to the app GUI, a number of enrichers that add relevant information about the client/market/product, and the trade database which stores all interactions for the bank’s own use as well as compliance requirements. As we work on both the incoming and outgoing messages, the scope covers both the quote requests, as well as the dealer’s responses back to the clients. 


The current system uses a weakly typed data structure to hold the RFQ data, according to a number of market-specific configuration files that guide how the objects are populated. Our goal, replacing this generic structure with a strongly typed C# object, thus involves a detailed investigation into the relevant data to be transferred, in terms of how the objects are populated, what product and market-specific information is added and how they are interpreted.

Two secondary goals are also explored, related to the messaging; using Protobuf binary serialization to reduce the message payload size from the current XML strings, and moving from Tibco Rendezvous messaging to Tibco Enterprise Messaging System. All three technologies relevant to the secondary goals are already in use elsewhere within the codebase, so our focus is on making efficient use of them, rather than understanding the implementation details.
The analysis phase was mostly carried out as a group, focusing on one process at a time, with individuals looking at a different practical implementation, commonly splitting the investigation in terms of the type of message (new, update, close). The development work was completed using agile methods and focused on test-driven development, with daily briefings within the team to coordinate the workflow, and meetings with our manager to provide oversight of the project.
The integration testing phase was a key part of the project, however our focus there was not on acquiring a detailed understanding of how the different build agents work, how different servers (development, user acceptance testing, production) are set up and how our work could be tested and implemented at the large scale. Instead, during the integration testing phase the credit team developers set up much of the infrastructure for us, as this was well away from the scope of our project. What this report does focus on is the step-by-step implementation of our solution, what was successfully tested and what is left for the credit team deploy after the handover.


2.	Potential approaches & related work



1.	Background Research : credit world
2.	Serialized/ desterilized method
3.	Analysis the existing system:
a)	Static perspective: class diagram (StarUML)
b)	Dynamic perpective: sequence diagram(SD edit)
 
Component	Target Technologies	Standard
Server	C#,Unity	Industry Standard
MOM	Tibco EMS, RMDS, Protobuf	Industry Standard
GUI	WPF	Industry Standard
Testing 	Nunit, Moq	Industry Standard
Project Management	JIRA	Industry Standard


3. Solution

We are working between the Gateway adapters and the RFQ Manager, where incoming and outgoing RFQs are transported via Tibco RV messages. The process for a one-way message is as follows:
1.	New RFQ received from the ION bus, in the form of a CustomRecord
2.	CustomRecord Transformed into a GefnericDataRecord
3.	GenericDataRecord serialized into an xml-string and added to a Tibco message
4.	Tibco (RV) message sent across to the RFQ Manager
5.	Message deserialized into a GenericDataRecord
6.	GenericDataRecord converted into a bondRfq
7.	bondRfq enriched with message routing and market information
8.	bondRfq serialized into an XML string for a Tibco (EMS) message and sent further
The outgoing process is similar and works as follows:
1.	RFQ Manager receives a response from the GUI as a BaseRfqClientResponse / BondRfqClientResponse
2.	Strong typed class converted into a GenericDataRecord and serialized to XML
3.	Deserialized into a GenericDataRecord in the gateways
4.	GDR enriched with market specific information
5.	Converted into a RecordEntry and sent to the Ion bus


Our primary focus is on replacing the weakly typed GenericDataRecord with a strongly typed object (IncomingRfq). As such, we need to create the relevant converters and serializers.
The secondary objective is using the Protobuf-format rather than XML strings for messaging
The end goal is to put in place a solution that is faster and more lightweight than the existing process, without compromising the flexibility/robustness of the GDR.
Using a common messaging class for incoming and outgoing messages is not sensible, as the relevant fields are significantly different, and some parts of the processes are already strongly typed and well designed.
Incoming messages
1.	Design incoming POCO (fields refer to here)
2.	Write unit test cases for related classes in Incoming RFQ message process sequence diagram
o	Start from (new) CustomRecordDataTransfer
3.	Design protobuf-net class: related classes in Zeus and MDMS
o	Zeus - https://itbox-svn/svn/CTT/CrederPricer/Zeus/trunk
o	MDMS - https://itbox-svn/svn/CTT/CrederPricer/Mdms/Service/trunk
4.	Implement and replace a (new) ObjectToStringTransformer
5.	Write unit test cases for related classes in New RFQ process sequence diagram in RFQ Manager
o	Start from (new) MessageAdapter
6.	Implement new classes
7.	Integration testing for whole incoming RFQ message (strategy and tools?)

Outgoing messages
The current outgoing message format (from Dealer's GUI through the RFQ Manager to the Gateway Adapters) is as follows:
•	RFQ Manager uses a strongly typed class, BaseRfqClientResponse and generates a GDR from it - this has 12 fields only, by the looks of it
•	The GDR is serialized, sent across to the Gateway Adapters and deserialized
•	The GDR is enriched with product-specific fields from the {{mkv.function.config}}s (up to 42, detailed in ResponsePOCO spreadsheet on this page)
o	Values are simply copied, with some altered keys (map -> mapName). Other values are introduced from fallback values (and using constants GatewayLoginConfig and TradingBookNumberConfig from_unity.GenericRfq.config
o	Resulting GDR is then used as basis for the CustomEntry (Ion). Using the same mkv.function.config-file.
o	Hence, no changes should be made at this stage to the data itself

Our proposed solution would work as follows:
1.	On the RFQ Manager side, use a strongly typed class, OutgoingRfq. This will have about 14-16 fields only
2.	Serialize and deserialize -> now in the GatewayAdapter solution
3.	Read the function (MkvFunctionParameterProvider to determine the market (Bloom/TWB/MAX) and the product type (various Accepts/DealerQuotes)
4.	Create a GDR, by combining the OutgoingRfq fields with the relevant market/product related fields as determined in step 3.
5.	Transform GDR into a RecordEntry (Ion format) as usual


	IncomingRfq consists of a number of fields (to cover all bond markets and products)
a)	Upside is that there is a single object, which covers all markets, and most likely any new ones – if fields are to be added they will be few and far between
b)	Downside is that there are empty fields in messages from any market, making things somewhat inefficient
c)	However, Protobuf supports optional fields! Messaging is the main bottleneck, and Protobuf eliminates the need to populate empty fields  profit
	OutgoingRfq is almost the same as the BondCacheDataWhatever
a)	New object as the purpose is renewed
b)	A few key differences too  ‘action’ which tells you about the purpose, leads to a switch statement which then picks an appropriate list of actions (string, for example: “customeraccept customeramend” – it would be silly to move this key piece of RFQ Manager logic over to the gateway adapters, hence that conversion is executed before.
c)	Gateway adapters deal very little with OutgoingRfq’s – two reasons.( 1) Enrichers need flexibility (2) Error handling is done using GDR’s, being sent to other proprietary systems and investigating those is beyond our scope
	Solution split into stages, following agile principles
a)	Stage 1 – Use our POCOs as the object to be transferred
b)	Stage 2a – Push the POCOs closer to the Ion-bus
c)	Stage 2b – Implement Protobuf-messaging
d)	Stage 3 – Merge 2a and 2b
e)	Stage 4 – Eliminate the GDR as an intermediary conversion between CustomRecord and IncomingRfq
	This allows us to make small changes, test them and move on, and increases our chances of having something useful to hand over, rather than a complete system that ‘almost’ does the job
<Architecture view corresponding to the one from chapter 2 – Background information

Fate


4. Evaluation


4.1 Strongly Typed /loosely typed
Const memory ,small memory allocation   /Non-const memory   
The setter has clear target / no clear target, the gateway adopter has to add or remove the corresponding setter
Use the serialized method without limits / only use standard .NET xml serialization system

It means "this language uses a type system that I find distasteful". A "strongly typed" language by contrast is a language with a type system that I find pleasant.
The terms are essentially meaningless and you should avoid them. Wikipedia lists eleven different meanings for "strongly typed", several of which are contradictory. This indicates that the odds of confusion being created are high in any conversation involving the term "strongly typed" or "weakly typed".
All that you can really say with any certainty is that a "strongly typed" language under discussion has some additional restriction in the type system, either at runtime or compile time, that a "weakly typed" language under discussion lacks. What that restriction might be cannot be determined without further context.
Yiyu sh
Instead of using "strongly typed" and "weakly typed", you should describe in detail what kind of type safety you mean. For example, C# is a statically typed language and a type safe language and amemory safe language, for the most part. C# allows all three of those forms of "strong" typing to be violated. The cast operator violates static typing; it says to the compiler "I know more about the runtime type of this expression than you do". If the developer is wrong, then the runtime will throw an exception in order to protect type safety. If the developer wishes to break type safety or memory safety, they can do so by turning off the type safety system by making an "unsafe" block. In an unsafe block you can use pointer magic to treat an int as a float (violating type safety) or to write to memory you do not own. (Violating memory safety.)
C# imposes type restrictions that are checked at both compile-time and at runtime, thereby making it a "strongly typed" language compared to languages that do less compile-time checking or less runtime checking. C# also allows you to in special circumstances do an end-run around those restrictions, making it a "weakly typed" language compared with languages which do not allow you to do such an end-run.
Which is it really? It is impossible to say; it depends on the point of view of the speaker and their attitude towards the various language features




4.2 Protobuf  vs  standard .NET serialization system & Json 

Reason #1: Schemas Are Awesome
Considering the goal of replacing a weakly-typed data format with a strongly-typed one, there are two key aspects when assessing the quality and performance of our work. Quantitatively, the strongly-typed message and Protobuf provide a lighter solution in terms of memory requirements, message size and data enriching, writing and reading. More crucially however, the strongly typed object provides a clearer overview of the RFQ messaging process, makes the gateways easier to update, refactor and debug, as the new system is much more rigid and coherent than the legacy solution.
Quantitatively, there are aspects of the system that improved – the strongly-typed classes put less strain on system performance, as the data takes less memory, is quicker to read and write. This is particularly evident in the serializing process. First off, the 


For our project , the protobuf can nerf the payload of our projecy,
Due to the privacy it should not go the 
There is a certain painful irony to the fact that we carefully craft our data models inside our databases, maintain layers of code to keep these data models in check, and then allow all of that forethought to fly out the window when we want to send that data over the wire to another service. All too often we rely on inconsistent code at the boundaries between our systems that don’t enforce the structural components of our data that are so important. Encoding the semantics of your business objects once, in protoformat, is enough to help ensure that the signal doesn’t get lost between applications, and that the boundaries you create enforce your business rules.
Reason #2: Backward Compatibility For Free
Numbered fields in proto definitions obviate the need for version checks which is one of the explicitly stated motivations for the design and implementation of Protocol Buffers.
Reason #3: Less Boilerplate Code
In addition to explicit version checks and the lack of backward compatibility, JSON endpoints in HTTP based services typically rely on hand-written ad-hoc boilerplate code to handle the encoding and decoding of Ruby objects to and from JSON. Parser and Presenter classes often contain hidden business logic and expose the fragile nature of hand parsing each new data type when a stub class as generated by Protocol Buffers (that you generally never have to touch) can provide much of the same functionality without all of the headaches. As your schema evolves so too will your proto generated classes (once you regenerate them, admittedly), leaving more room for you to focus on the challenges of keeping your application going and building your product.
Reason #4: Validations and Extensibility
The required, optional, and repeated keywords in Protocol Buffers definitions are extremely powerful. They allow you to encode, at the schema level, the shape of your data structure, and the implementation details of how classes work in each language are handled for you. The Rubyprotocol_buffers library will raise exceptions, for example, if you try to encode an object instance which does not have the required fields filled in. You can also always change a field from beingrequired to being optional or vice-versa by simply rolling to a new numbered field for that value. Having this kind of flexibility encoded into the semantics of the serialization format is incredibly powerful. Yes 
Since you can also embed proto definitions inside others, you can also have generic Request andResponse structures which allow for the transport of other data structures over the wire, creating an opportunity for truly flexible and safe data transfer between services. Database systems like Riak use protocol buffers to great effect - I recommend checking out their interface for some inspiration.

Reason #5: Easy Language Interoperability
Because Protocol Buffers are implemented in a variety of languages, they make interoperability between polyglot applications in your architecture that much simpler. If you’re introducing a new service with one in Java or Go, or even communicating with a backend written in Node, or Clojure, or Scala, you simply have to hand the proto file to the code generator written in the target language and you have some nice guarantees about the safety and interoperability between those architectures. The finer points of platform specific data types should be handled for you in the target language implementation, and you can get back to focusing on the hard parts of your problem instead of matching up fields and data types in your ad hoc JSON encoding and decoding schemes.

Protocol Buffers offer several compelling advantages over JSON for sending data over the wire between internal services. While not a wholesale replacement for JSON, especially for services which are directly consumed by a web browser, Protocol Buffers offers very real advantages not only in the ways outlined above, but also typically in terms of speed of encoding and decoding, size of the data on the wire, and more.


5. Impact for client and other stakeholders

The Positive Impact:
The payload has been largely reduced because of size reduction of the communication object. 


The negative Impact:
The new system is hard to maintain. When an new attribute adds, the corresponding setter and getter should also be added.

6. Interesting lessons for other software engineers

From this project we have consolidated our knowledge of Real-Time data distribution engine, in terms of their functions and limitations. 
After that, we have learnt about researching on literatures and other resources (the TDD /Jira  planning  developing ) that are available on the Internet. These resources have made our progress much easier, especially in the initial stage, than if we have to do everything from stretch. In this sense, we hope that we will be building useful tools for others in the future. 
Furthermore, we have learnt about integration of external tools into our code. However, the more external tools that we are employing, the more dependent we are on them. For example, we have adopted JGit in our code. We have used the diff function and the running time required for our tool is largely determined by the efficiency of the external tool. Therefore, optimization could be a concern. 
We trying to finish, our study is trying to complish
During the development, since we use Git diff to compare the files in different revisions, we studied how the output of the Git diff is different from the traditional diff output. In addition, we deepened our understanding on how to measure the similarity between two strings by expressing the algorithm to compute the Levenshtein distance by Java programming language. 
Lastly, we have experienced working as a team in software development. This involved organization of tasks, communication and dependencies on each other. For example, the person who designed the implementation has to explain clearly to other, so that everyone works in the same direction. Fortunately, the group discussion of literature has made us understand the topic better.

The strategy of decreasing payload of server is from reducing the cost of transmission cost, and the transmission fee depends on the transmission message itself.

But surely they mean something other than “unattractive” or “attractive”!

I do exaggerate somewhat for comedic effect. So lets say: a more-strongly-typed language is one that has somerestriction in its type system that a more-weakly-typed language it is being compared to lacks. That’s all you can really say without more context.

How can I have sensible conversations about languages and their type systems then?

You can provide the missing context. Instead of using “strongly typed” and “weakly typed”, actually describe the restriction you mean. For example, C# is for the most part a statically typed language, because the compiler determines facts about the types of every expression. C# is for the most part a type safe language because it prevents values of one static type from being stored in variables of an incompatible type (and other similar type errors). And C# is for the most part a memory safe language because it prevents accidental access to bad memory.
Thus, someone who thinks that “strongly typed” means “the language encourages static typing, type safety and memory safety in the vast majority of normal programs” would classify C# as a “strongly typed” language. C# is certainly more strongly typed than languages that do not have these restrictions in their type systems.
But here’s the thing: because C# is a pragmatic language there is a way to override all three of those safety systems. Cast operators and “dynamic” in C# 4 override compile-time type checking and replace it with runtime type checking, and “unsafe” blocks allow you to turn off type safety and memory safety should you need to. Someone who thinks that “strongly typed” means “the language absolutely positively guarantees static typing, type safety and memory safety under all circumstances” would quite rightly classify C# as “weakly typed”. C# is not as strongly typed as languages that do enforce these restrictions all the time.
So which is it, strong or weak? It is impossible to say because it depends on the point of view of the speaker, it depends on what they are comparing it to, and it depends on their attitude towards various language features. It’s therefore best to simply avoid these terms altogether, and speak more precisely about type system features. But for our project, it seems not that simple

7. Future work

Shift from RV to EMS messaging:
1) Tibco RV is proffered choice for high speed messaging e..g publish of market data etc while Tibco EMS which is based upon JMS implementation is mostly used for more reliable messaging e.g. Order and trade and mostly work on acknowledgment . 

2) Also topic and queue created on Tibco EMS are static in nature and they get created on Tibco EMS Server while Subject of Tibco RV is dynamic in nature.

3) Tibco RV works on Bus model every node connected to bus have RVD running so no single point of failure if one node goes down other can still communicate with each other while in case of Tibco EMS work on Hub and Spoke model where  Tibco EMS Server is Single Point of failure because all topics and queues were created on this and publisher and subscriber connects to it , so if it went down all traffic will be stopped , though Tibco EMS Server could have another failover instance which can become primary in case required.

8. Reference


http://blog.marcgravell.com/search/label/protobuf-net
http://www.codeproject.com/Articles/642677/Protobuf-net-the-
unofficial-manual
