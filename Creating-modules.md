# Overview
In this page we will learn how to create your own module for BIO language. We will talk about built-in module, that is one implemented in BIO interpreter.

# Goals
Our goal would be to create tcp module, that will allow us to listen for incoming connections on some port, connect to another computer with given ip address and port and send and receive data. We will define this functions to achieve this:

* TCP_LISTEN(port) - listens for connections on given port. Returns connection id
* TCP_CONNECT(ip_address, port) - tries to connect with machine with given ip address on given port. Returns connection id
* TCP_CLOSE(conn_id) - closes connection with given connection id
* TCP_SEND(conn_id, value) - sends value (can be: int, float, string and bool)
* TCP_RECV_INT(conn_id) - returns received int value
* TCP_RECV_FLOAT(conn_id) - returns received float value
* TCP_RECV_STRING(conn_id) - returns received string value
* TCP_RECV_BOOL(conn_id) - returns received bool value

Connection id is value that identifies connection (could be int or struct, we will discover this later).

# Creating functions definitions in xml file
First thing we need to do is to define this functions in xml file. Our module name is `tcp` so our xml file would be `tcp.xml`. We will create it in compiler inside `/pl/rcebula/res` package. You can see there other modules definitions like math.xml or basic.xml.

Structure of this file is like this ([] - means optional, {} - means zero or more occurrences):
```
<functions>
  {<function>
    <name>FUN_NAME</name>
    [<alias>FUN_NAME_ALIAS</alias>]
    <params>
      {<param [repeat="true/false"] [optional="true/false"]>
        ALL/ID/CALL
      </param>}
    </params>
  </function>}

  {<event>
    <name>EVENT_NAME</name>
    <params>
      {<param [repeat="true/false"] [optional="true/false"]>
        ALL/ID/CALL
      </param>}
    </params>
  </event>}
</functions>
```