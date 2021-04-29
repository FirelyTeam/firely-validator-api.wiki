### mixed-type-slicing
The discriminator slices twice on type, the second discriminator
stepping into a resolve() for a reference. But: the first slice (String)
is not a reference and so has no constraint for that second discriminator.
We could fix this (see https://github.com/FirelyTeam/firely-net-sdk/issues/1686)

### bundle-duplicate-ids-not/bundle-mni-patientOverview-bundle-example1
These tests require us to unzip an NPM package with profiles
(and when we've fixed that: they contain profile slicing which we have
never really tested, so you know what's going on if that fails).

### bundle-india/bundle-india-bad
These tests used to give "cannot resolve reference" (which was incorrect),
but now correctly resolve within the bundle. However, they now trigger
circular dependency erros (multiple profiles against same location???)

### containedToContainer
This unit test uses "#" to refer to the container resource, which is something
we have not implemented AND seems to fail the "ref-1" constraint. See
https://jira.hl7.org/browse/FHIR-31732 and https://github.com/FirelyTeam/firely-net-sdk/issues/1688