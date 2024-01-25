As part of making the FhirPath engine useable and performant across POCO and ITypedElement-based data, we are investigating new/better ways of getting data into the FhirPath engine. Currently, all data must be in `ITypedElement` form, but there are additional requirements that are not explicitly clear from the `ITypedElement` contract. We will discuss these below, as input to a possible re-design.

* Need to be able to refer to the %resource, %rootResource and %context 
* Need to be able to convert data from FHIR Quantity types to System.Quantity
* Need to be able to navigate through the tree of elements
* Need to know the type of data to implement `as()` and `ofType()` and check the root node's type.
* Need to be able to identify lists, know the size of the list and get an element at an index
* Need to be able to obtain full reflection type info (https://build.fhir.org/ig/HL7/FHIRPath/#reflection)
* Need to be able to resolve contained resources and bundled resources by id
* Need to detect null/empty values
* Need to know the name of a node
* Might need equality and comparison operators on non-system types.
* Might need general conversion operators from non-system types to other types.
* Might need to be able to read annotations
* Might need to know the location of the node for a `trace()` message.

