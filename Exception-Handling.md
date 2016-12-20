# Exception messages
ExceptionMessages class contains generic error messages to use.

# Exception types
Exceptions should be categorized by type. The following types exist:
UNKNOWN, NO_IMPL, BIZ_RULE, AUTH_EXC, AUTH_TIMEOUT, AUTHORIZATION, FIELD_VALIDATION,
RE_FIELD_MISSING, ADVISORY, PROCESSING_EXCEPTION, APPLICATION_ERROR

# Exceptions
Some general purpose exceptions that can be used in all applications, are already included. 
The list can be easily extended.

## Generic exception
Application specific exceptions should extent this class. 

## Invalid session exception
When a client tries to communicate with expired or uninitialized session id.

## No session id exception
When session id is missing or has a nil value.

## Resource not found exception
Usually for crud operations, when the client refers to a non existing resource.

## Session not found exception
When a client tries to communicate with a seesion id not yet known to the application.

# NOTE:
The controller should not catch any exceptions, as there is a controller advisor that handles them.
below is the list of the exceptions currently managed, and the response to expect 
(Exception - Type - HttpStatus):

* HttpMessageNotReadableException - BIZ_RULE - 400
* HttpRequestMethodNotSupportedException - NO_IMPL - 400
* RollbackException.class - APPLICATION_ERROR - 500
* NoSessionIdException - ADVISORY - 400
* SessionNotFoundException - ADVISORY - 400
* InvalidSessionException - ADVISORY - 400
* ResourceNotFoundException - ADVISORY - 404
* MethodArgumentNotValidException - FIELD_VALIDATION - 400
* GenericException - APPLICATION_ERROR - 500
* Exception - UNKNOWN - 500