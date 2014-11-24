Exceptional cases are thrown as Java Exceptions, and are converted by the system to Soap Faults and transmitted as such to the client. The client library then translates them back to Exceptions containing the additional Soap Fault data.

It's easy for the web service server method: Just throw a certain kind of Exception.
It's easy for the web service client: catch the kinds of Exceptions you want to catch, and have all the detail info at hands.


## Web Service Methods

Example code:

    @WebMethod
    public String foo() throws WebServiceException {
        throw new InternalServerErrorWebServiceException(Retry.unknown(), false);
    }

## HTTP Status Codes

Soap faults should be sent to the client over HTTP with a status code of 500 in case of a server error, and 400 in case of a client mistake. However, this is not strict. Client errors could also be sent as a 500. Or all errors could go with a 200. There are setups where the error codes cause problems (firewalls). 

Note that any other codes than 200, 202, 400 and 500 are not permitted by the SOAP 1.2/HTTP specification. And for example the JAX-WS reference implementation throws a ClientTransportException and therefore hides the soap fault the the server sends any other response code. If the message is in SOAP 1.1/HTTP format, 400 isn't allowed either.

It is not up to this library to select the code.


## Exception Names

Exceptions are named by who's to blame, not who threw the exception. A server can throw a `ClientException` just like in HTTP a server can return a code 400 (client error).

## Exception Translation

On the client there are the `DefaultClientExceptionTranslator` and `SoapFaultExceptionTranslator` classes. They take what's coming from the server and put it back into a nice Exception object.

On the server there's the `WebServiceExceptionTranslator` class. Any exception that already is a `WebServiceException` goes through untouched. It was carefully selected as exception type by the user's server application code. Other "basic" Java exception types including `IllegalArgumentException`, `UnsupportedOperationException`, `NullPointerException` etc are converted to a matching `InternalServerErrorWebServiceException`.

