As part of making the Validator, FhirPath & CQL engine useable and performant across POCO and ITypedElement-based data, we are investigating new/better ways of getting data into these engines. Currently, all data must be in `ITypedElement` form for the validator and FhirPath and in POCO form for the CQL engine. It is not immediately clear from the definitions of POCOs and ITypedElement which features are essential for the engines to function, so we will discuss these below, as input to a possible re-design. Note that neither ITypedElement not the POCOs actually support all these, hence we currently have sub-optimal (aka hacks) in place to make this work at all.

## For FhirPath
* Need to be able to navigate through the tree of elements
* Need to be able to get the value of a node as CQL/System type
* Need to know the  element name of a node
* Need to be able to identify lists, know the size of the list and get an element at an index
* Need to detect null/empty values
* Need to know the type of data to implement `as()` and `ofType()` and check the root node's type.
* Need to be able to refer to the `%resource`, `%rootResource` and `%context`
* Need to be able to resolve contained resources and bundled resources by id, starting from %rootResource (or %context?)
* Need to be able to convert data from FHIR `Quantity` types to `System.Quantity`

* Might need to be able to obtain full reflection type info (to implement https://build.fhir.org/ig/HL7/FHIRPath/#reflection)
* Might need equality and comparison operators on non-system types.
* Might need general conversion operators from non-system types to other types.
* Might need to be able to read annotations
* Might need to know the location of the node for a `trace()` message.

## For the Validator
* Need to be able to navigate through the tree of elements
* Need to be able to get to the value of a node as CQL/System type, although a serialized form is acceptable too
* Need to know the element name of a node, although a suffixed ([x]) form is acceptable too
* Need to be able to identify lists and get an element at an index
* Need to detect null/empty values
* Need to know the type of data only when this is not known from the definition (e.g. at contained, or a choice type)
* Need to be able to resolve an internal reference
* Need to know the location (instance path) of an element for use in diagnostic messages
* Need to know the definition path (including slice) of an element for use in diagnostic messages
* Need to know that data is bindeable or orderable
* Might need to be able to set annotations