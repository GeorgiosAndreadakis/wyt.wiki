
Resource pact:
* GET /pact  - get the default pact
* PUT /pact  - sets changes to the pact

A pact has the following attributes:
* title: String
* members: List<String>
* selectionStrategy: String
* confirmationStrategy: String

Resource turn:
* GET /turn - get the current turn

A turn has the following attributes:
* candidate: String
* lastConfirmation: String (contains the member and the timestamp of the confirmation)