As part of making the FhirPath engine useable and performant across POCO and ITypedElement-based data, we are investigating new/better ways of getting data into the FhirPath engine. Currently, all data must be in `ITypedElement` form, but there are additional requirements that are not explicitly clear from the `ITypedElement` contract. We will discuss these below, as input to a possible re-design.

* Need to be able to navigate through the tree of elements
* Need to be able to get the value of a node as CQL/System type
* Need to know the (element)name of a node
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
