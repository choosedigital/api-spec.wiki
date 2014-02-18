For U.S. transactions, a large portion of the eBooks available are under what’s referred to as the “agency” model. The price for agency books may vary based on the customer's physical location, therefore a validated address is required to get a purchase price. 

Use the [address validation](https://github.com/choosedigital/api-spec/blob/master/resources/Address.md#validate) service to get a valid address prior to making a detail or purchase call.

A detail call without an address will include a pre-tax price ("Additional tax may apply."). A detail call to the api with an invalid address will result in an error code response.