# Table of Contents

&nbsp;1. [Overview](#overview)

&nbsp;2. [Quick guide](#quick-guide)

&nbsp;3. [Detailed explenaition](#detailed-explenaition)

&nbsp;&nbsp;&nbsp;3.1 [Goals](#goals) 

&nbsp;&nbsp;&nbsp;3.2 [Creating functions definitions in xml file](#creating-functions-definitions-in-xml-file)

&nbsp;&nbsp;&nbsp;3.3 [Module and function implementation](#module-and-function-implementation)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.3.1 [Module](#module)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.3.2 [Function](#function)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.3.3 [Create own error](#create-own-error)

&nbsp;&nbsp;&nbsp;3.4 [Create documentation file](#create-documentation-file)

&nbsp;&nbsp;&nbsp;3.5 [Tests](#tests)

# Overview
In this page we will learn how to create your own module for BIO language. We will talk about built-in module, that is one implemented in BIO interpreter.

# Quick guide
1. Create `module_name.xml (tcp.xml)` file inside compiler `/pl/rcebula/res` package with all functions and events definitions.
2. If you want your module be default, go to `/pl/rcebula/preprocessor/Modules.java` file in compiler, jump to line 35 and add your module to defaultModules set: `add(new Module("module_name"));`
3. Create `ModuleNameModule (TcpModule)` class that extends `Module` class. Put it in interpreter `/pl/rcebula/module/modules` package. Implement all required methods.
4. Register this module inside `/pl/rcebula/module/BuiltinFunctions` class. Go to line 60 in this class and add this line: `putModule(new ModuleNameModule()) (putModule(new TcpModule()))`.
5. Go back to your module class and create private inner class for every function that you define. This classes must implement `IFunction` interface. So for example for function `TCP_LISTEN` create class like that:
`private class TcpListenFunction implements IFunction`.
6. Implement function behavior inside `call` Override function. Use classes from `/pl/rcebula/module/utils` package like: `TypeChecker`, `Collections`, `ErrorCodes` and more.
7. Register newly created function class inside module Override function `createFunctionsAndEvents`. Do it using `putFunction` function. For example: `putFunction(new TcpListenFunction())`.
8. [optional] Create documentation file for this module. Create file `module_name.bd (tcp.bd)` in `/doc/modules` catalog (assuming root is in the top catalog of BIO project). After that run `./biodoc.py` script and if you want to update documentation on website also `./scp_doc_to_pi.sh` from parent catalog.
9. [optional] Write tests for this module. Go to `/tests` catalog and create file `module_name.biot` with proper tests.

# Detailed explenaition
## Goals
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

## Creating functions definitions in xml file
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
And that's all on compiler side. Now we will create actual implementation of this functions on interpreter side and write documentation for them.

## Making module default
To make your module default module, go to file `/pl/rcebula/preprocessor/Modules.java` in compiler, jump to line 35 and add this line: `add(new Module("module_name"));`

## Module and function implementation

### Module

First thing we need to do at interpreter side is to create new class that would extend `Module` abstract class. This class contains two helpful methods: `putFunction` and `putEvent`. We will create our class inside `/pl/rcebula/module/modules` package and named it `TcpModule`. We will also implement all unimplemented methods (that is `getName` and `createFunctionsAndEvents`). After this our class should look like this:
```
public class TcpModule extends Module
{
    @Override
    public String getName()
    {
        throw new UnsupportedOperationException("Not supported yet.");
    }

    @Override
    public void createFunctionsAndEvents()
    {
        throw new UnsupportedOperationException("Not supported yet.");
    }
}
```
Now we need to fill functions body. Function getName should return string with module name, same as the xml file name (without .xml extension). So in our case that would be:
```
@Override
public String getName()
{
    return "tcp";
}
```
For now we will leave `createFunctionsAndEvents` function as it is and go to `/pl/rcebula/module/BuiltinFunctions` class. Here we need to register our newly created module. To do that go to line 60, and add below comment saying `ADD YOUR MODULE HERE` this line:
```
putModule(new TcpModule());
```

### Function

Now return to our TcpModule class. We will declare first function: `TCP_LISTEN`. To do this we will create private inner class named `TcpListenFunction` that will implement `IFunction` interface. It will look like this:
```
private class TcpListenFunction implements IFunction
{
    @Override
    public String getName()
    {
        throw new UnsupportedOperationException("Not supported yet.");
    }

    @Override
    public Data call(List<Data> params, CallFrame currentFrame, Interpreter interpreter)
    {
        throw new UnsupportedOperationException("Not supported yet.");
    }
}
```
Now we can register this function inside module. To do that go to `createFunctionsAndEvents` function and paste this:
```
putFunction(new TcpListenFunction());
```

Now go back to `TcpListenFunction` class. Again we need to fill functions body. For `getName` function we will do same here as for module `getName` function:
```
@Override
public String getName()
{
    return "TCP_LISTEN";
}
```
For `call` function we will implement exact behavior of our function. This function take as parameters list of passed parameters, interpreter instance and current call frame instance. Check if given parameters types are proper with `TypeChecker` class (or other classes inside `/utils/type_checker` package). If your function returns new type of error add it to `/utils/error_codes/ErrorCodes` enum and also create helper static function for constructing this errors in `/utils/error_codes/ErrorConstruct`. If your function operates on single datas and collections use `/utils/Collections` class. Try to keep [conversions conventions] (http://rcebula.ovh/bio/doc/#basic-info-conversions) given for BIO language. See other modules implementation for proper details. 

Now we will implement `call` function for `TcpListenFunction` class. First lines would look like this:
```
// parametr: <all>
Data par = params.get(0);
            
// sprawdź czy typu int
TypeChecker tc = new TypeChecker(par, getName(), 0, par.getErrorInfo(), interpreter, DataType.INT);
if (tc.isError())
{
    return tc.getError();
}
            
// pobierz numer portu
int port = (int)par.getValue();
```
This is standard way to get parameters and check their types. Here we are using `TypeChecker` class to check if first passed parameter is of type int. Then if it is we cast this parameter value to int. If it isn't we are returning proper error.

Next is logic behind creating ServerSocket, accepting connection and adding it to map:
```
 try
 {
     // sprawdź czy istnieje już w mapie serverSockets
     // jeżeli nie to dodaj nowy ServerSocket
     if (!serverSockets.containsKey(port))
     {
         serverSockets.put(port, new ServerSocket(port));
     }

     // oczekuj na połączenie od klienta
     ServerSocket ss = serverSockets.get(port);
     Socket socket = ss.accept();

     // dodaj do mapy sockets
     Data connectionId = Data.createIntData(addSocket(socket));

     // zwróc connection id
     return connectionId;
 }
 catch (IOException ex)
 {
     return ErrorConstruct.TCP_CONNECTION_ERROR(getName(), par.getErrorInfo(), interpreter);
 }
```
There are two important things to notice here. First is that you will return Data object. You can create one by calling one of it's many static methods createXxxData (like createIntData here).
```
// dodaj do mapy sockets
Data connectionId = Data.createIntData(addSocket(socket));

// zwróc connection id
return connectionId;
```

### Create own error

Second thing is that this method can return new type of error: TCP_CONNECTION_ERROR. To create new error go to `/utils/error_codes/ErrorCodes` and add your new error to the enum values list: 
```
TCP_CONNECTION_ERROR(100);
```
Optional modules errors should start from 100 and increase by one. Next thing is to add static method to help create this error inside `/utils/error_codes/ErrorConstruct` class:
```
public static Data TCP_CONNECTION_ERROR(String funName, ErrorInfo ei, Interpreter interpreter)
{
    String message = "tcp connection error";
        
    MyError myError = new MyError(funName, message, ErrorCodes.TCP_CONNECTION_ERROR.getCode(), 
           null, ei, interpreter);
        
    return Data.createErrorData(myError);
}
```
Then when you need to return error of this type, use this static method to create one:
```
return ErrorConstruct.TCP_CONNECTION_ERROR(getName(), par.getErrorInfo(), interpreter);
```
You should also add this error to documentation. To do that go to `/doc/modules/error_codes.html` and add line with new error like this:
```
<tr><td>100</td><td>TCP_CONNECTION_ERROR</td></tr>
```
And finally go to `/lib/stdlib/errors.biom` file, and add this line:
```
#DEFINE(TCP_CONNECTION_ERROR, 100) 
```

That is all about creating module and function. Repeat this process for every function in your module. You can see whole code for this module [here] (https://github.com/bercik/BIO/blob/develop/impl/bio/src/pl/rcebula/module/modules/TcpModule.java).

## Create documentation file
Next thing you need to do is to document your module. To do that go to `/doc/modules` and create new file `tcp.bd`. Inside put this:
```
!optional

!name TCP_LISTEN
!desc Listens on given <i>port</i> for tcp connection.
!param port (int) 
!return (int) connection id.
!error (BAD_PARAMETER_TYPE) If <i>port</i> isn't int
!error (TCP_CONNECTION_ERROR) If tcp connection failed

```
First line tells that this module is optional. Than there is blank line. Next is function TCP_LISTEN documentation. After !name write function name. After !desc write function description. After !param write parameter name and in brackets allowed types. After !return write possible returned types (without error). You can also use !alias and !repeat. See other *.bd files for details.

After you create and save *.bd file run `./biodoc.py` script to generate documentation html file. If you want to copy it on server also run `./scp_doc_to_pi.sh` script from `/doc/` catalog.

## Tests
Final thing to do is to test your module. Normally you would go to `/tests/` catalog and create `module_name.biot` file. In this case we need to write client and server programs and run them simultaneously. So we will create catalog `tcp` and inside create two files: `client.bio` and `server.bio`. Content of this files would be:

client.bio
```
#IMPORT("tcp")

@ connect twice to server, than exchange some data
def onSTART()
   AS_LOC(server1, TCP_CONNECT("localhost", 5000))
   @ try connect for some time
   AS_LOC(server2, none)
   FOR
   (
      AS_LOC(i, 0),
      LS(i, 1000),
      CALL
      (
         AS_LOC(server2, TCP_CONNECT("localhost", 5001)),
         IF(IS_INT(server2), BREAK())
      ),
      INC(i)
   )

   ASSERT_EQ(TCP_RECV_INT(server1), 10)
   TCP_SEND(server2, true)
   ASSERT_EQ(TCP_RECV_STRING(server2), "test żółć")
   ASSERT_EQ(TCP_RECV_FLOAT(server1), 0.55)
   TCP_SEND(server1, 20)

   TCP_CLOSE(server1)
   TCP_CLOSE(server2)
end
```

server.bio
```
#IMPORT("tcp")

@ wait for two clients, than exchange some data
def onSTART()
   AS_LOC(client1, TCP_LISTEN(5000))
   AS_LOC(client2, TCP_LISTEN(5001))

   TCP_SEND(client1, 10)
   ASSERT_EQ(TCP_RECV_BOOL(client2), true)
   TCP_SEND(client2, "test żółć")
   TCP_SEND(client1, 0.55)
   ASSERT_EQ(TCP_RECV_INT(client1), 20)

   TCP_CLOSE(client1)
   TCP_CLOSE(client2)
end

```

On server side we are listening for two clients, than exchange some data. On client side we connect to the server twice, and second time we try do this for some time. We will also create bash script to automatically compile and run this two programs. It would look like this:
```
#!/bin/bash
echo "compile client.bio"
bioc client.bio -o client.cbio
echo "compile server.bio"
bioc server.bio -o server.cbio

echo "running server"
bio server.cbio &
sleep 1
echo "running client"
bio client.cbio &
```
Name it `compile_and_run.sh`. If everything is ok you should see this after running it:
```
compile client.bio
compile server.bio
running server
running client
```