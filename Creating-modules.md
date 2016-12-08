# Overview
In this page we will learn how to create your own module for BIO language. We will talk about built-in module, that is one implemented in BIO interpreter.

# Goals
Our goal would be to create tcp module, that will allow us to listen for incoming connections on some port, connect to another computer with given ip address and port and send and receive data. We will define this functions to achieve this:

* TCP_LISTEN(port) - listens for connections on given port. Returns connection id
* TCP_CONNECT(ip_address, port) - tries to connect with machine with given ip address on given port. Returns connection id
* TCP_CLOSE(conn_id) - closes connection with given connection id
* TCP_SEND(conn_id, value+) - sends one or more values (can be: int, float, string and bool)
* TCP_RECV_INT(conn_id) - returns received int value
* TCP_RECV_FLOAT(conn_id) - returns received float value
* TCP_RECV_STRING(conn_id) - returns received string value
* TCP_RECV_BOOL(conn_id) - returns received bool value

Connection id is value that identifies connection (could be int or struct, we will discover this later).

# Creating functions definitions in xml file
First thing we need to do is to define this functions in xml file. Our module name is `tcp` so our xml file would be `tcp.xml`. We will create it in compiler inside `/pl/rcebula/res` package. You can see there other modules definitions like math.xml or basic.xml.

Structure of this file is like this ([] - means optional, {} - means zero or more occurrences):
```
<?xml version="1.0" encoding="UTF-8"?>

<functions>
  {<function>
    <name>FUN_NAME</name>
    [<alias>FUN_NAME_ALIAS</alias>]
    <params>
      {<param [repeat="true/false"] [optional="true/false"]>
        all/id/call
      </param>}
    </params>
  </function>}

  {<event>
    <name>EVENT_NAME</name>
    <params>
      {<param>
        all
      </param>}
    </params>
  </event>}
</functions>
```
Few important things to notice here:

1. tag param inside tag function can take one of two optional attributes, but not two at same time. This is repeat attribute which tells that this parameter can be repeated, and optional attribute which tells that this parameter can occur zero or one time.
2. tag param can take three values: all, id and call. This informs compiler of what type should be this parameter. All means that this can be anything. Id means that this must be identifier (like x or vec.x). Call is used for special builtin functions and means that this parameter must be function call.

So with this knowledge we can create `tcp.xml` file. It should look like this:
```
<?xml version="1.0" encoding="UTF-8"?>

<functions>
    
    <function>
        <name>TCP_LISTEN</name>
        <params>
            <param>
                all
            </param>
        </params>
    </function>
    
    <function>
        <name>TCP_CONNECT</name>
        <params>
            <param>
                all
            </param>
            <param>
                all
            </param>
        </params>
    </function>
    
    <function>
        <name>TCP_CLOSE</name>
        <params>
            <param>
                all
            </param>
        </params>
    </function>
    
    <function>
        <name>TCP_SEND</name>
        <params>
            <param>
                all
            </param>
            <param>
                all
            </param>
            <param repeat="true">
                all
            </param>
        </params>
    </function>
    
    <function>
        <name>TCP_RECV_INT</name>
        <params>
            <param>
                all
            </param>
        </params>
    </function>
    
    <function>
        <name>TCP_RECV_FLOAT</name>
        <params>
            <param>
                all
            </param>
        </params>
    </function>
    
    <function>
        <name>TCP_RECV_STRING</name>
        <params>
            <param>
                all
            </param>
        </params>
    </function>
    
    <function>
        <name>TCP_RECV_BOOL</name>
        <params>
            <param>
                all
            </param>
        </params>
    </function>
    
</functions>
```