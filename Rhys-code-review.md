I’ve had a quick scan of the various branches and have noted a few things to address...

MEF

IncomingRfq

typeof(IncomingRfq).GetProperty(keyName).SetValue(this, value, null);

- although typeof(IncomingRfq) can be used in this instance GetType() is generally preferred within instance classes over typeof() as it will explicitly relate to the current type which may not be known at design-time, will enable generic types to be referenced and will survive refactoring (although R# does a good job of class renames)

- presuming that keyName is a valid property identifier and that GetProperty returns a value, but catching a NullRefException is a practice called 'Design-by-Exception' and is generally frowned-upon. Rather than throw and catch exceptions it is better practice to include a null check on the result of GetProperty and control the flow through the code that way, as it makes the code (and the intention of the code) more readable. As it stands it implies that GetProperty should always return a value, which is obviously not the case.

Also, raising an exception is a costly process (mostly due to the generation of the stack trace) so exceptions should be left for exceptional cases - i.e unexpected scenarios, rather than one that can be identified and handled such as this one.

- overall, the use of reflection to set the underlying properties isn't quite what we're after. We are still left with the brittleness of the GDR and its 'magic strings' and finite support for value types, rather than having a strongly-typed class to use. The original idea was to have a first-class CLR type with accessible property getters and setters, and where we are interfacing with untyped dictionaries we would introduce a mapping layer, i.e a class that takes the dictionary of values and applies it to the respective properties on the IncomingRfq instance. This makes the mapping logic visible whilst keeping the strong-typing that we're after. 

Can you change to remove the reflection accessors, please. 


Other

	Remove DummyTest.cs from Mef.Ion.Tests.Unit
	Include or delete CustomRecordDataTransformerNewTest.cs from Mef.Ion.Tests.Unit
	TibcoIncomingRfqFieldReaderWriter
TibcoOutgoingRfqFieldReaderWriter
TibcoProtobufSerializedFieldReaderWriter 
- these are implementation classes so don't really sit within the MEF solution they are just type-wrappers with no shared business logic. In other projects these have been implemented in the solutions where they are needed. Granted, this is a subjective point but in these cases we should adhere to the method used previously unless there’s a strong argument to do it differently.
	informal log/error messages such as this seem a good idea at the time but are not very well received, generally (the legacy codebase here is littered with them, however):
                                throw new InvalidOperationException("Cannot change the Id on the fly like that!");

RFQ

	What are the 2 extra .ctor overloads on BondGenericRfqMorphEngineConnector used for? Are they needed?


General

	Can you ensure your VS IDE settings include the following, please: 
https://wiki.fr.world.socgen/display/1881474/Team+Practices#TeamPractices-VisualStudioSettings

	No commented-out code left in, please


Let me know if you have any comments or disagree with any of the above.

Cheers,

Rhys
