# Instantiation

A RecastError class is thrown when receiving an non-200 response from Recast.AI by the text_converse, text_request and file_request [Client](https://github.com/RecastAI/SDK-NodeJS/wiki/Class-Client) methods. This error can also be thrown by the static methods set_memory, reset_memory, and reset_conversation of the [Conversation](https://github.com/RecastAI/SDK-Ruby/wiki/Class-Conversation) methods.

As it inherits from ::Exception, it implements the default exception methods.