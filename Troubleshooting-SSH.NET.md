If you encounter problems using the library, use this page as a reference on how to try find the source of the problem.

Please ensure you are using the latest release of **SSH.NET**. If you are already using the latest release, then download and compile the latest source code. Don't forget to update your project(s) reference(s).

#Table of Contents#

1. How to narrow your problem down  
  1. Frequently experienced SSH.NET exceptions  
  1. System.Net.Socket exceptions  
  1. NET TraceSource and TraceListeners  
1. SSH server assisted troubleshooting  
  1. Log files 
  1. Debugging mode  
    1. Debug level  
    1. Foreground process  
1. Unsupported remote systems
  1. Watchguard Firewall 

##How to narrow your problem down##

By creating the simplest possible code that reproduce the problem you are having, it will be easier to debug and to pinpoint exactly where and why the problem is happening. So take some time to create code that can reproduce the problem.

###Frequently experienced SSH.NET exceptions###

**"Key exchange negotiation failed"**

The client and the server cannot find a common algoritm for exchanging keys.  

To find out what kind of algorithms the server supports, you can put a breakpoint in the `Start(Session, KeyExchangeInitMessage)` method in *Security\KeyExchange.cs*.

**"No suitable authentication method found to complete authentication."**

The server is expecting a password/key authentication, but the client is sending a key/password, or an authentication mechanism that is not commonly supported by both client and server.

###System.Net.Socket exceptions###

Sometimes the server doesn't know what to do, and it just closes the connection and you'll get 
*An existing connection was forcibly closed by the remote host* exception.

If you get any of the following exception descriptions, it might be a problem on the computer you are running the program from, or the network you are on, and you should try your program on a different computer and network:

* A blocking operation was interrupted by a call to WSACancelBlockingCall 
* Connection was lost 
* A request to send or receive data was disallowed because the socket is not connected and (when sending on a datagram socket using a sendto call) no address was supplied  

###.NET TraceSource and TraceListeners###

**SSH.NET** contains some tracing functionality, but at the time of writing, this is very limited.  

The XML samples here should be put in the application configuration file under the **configuration** -> **system.diagnostics** element.

The samples here are based on samples posted in [Durgaprasad Gorti's WebLog](http://blogs.msdn.com/b/dgorti/) at [Using System.Net Tracing](http://blogs.msdn.com/b/dgorti/archive/2005/09/18/471003.aspx).

**System.Net.Sockets**

The **System.Net.Sockets** namespace has some tracing options, this is how you enable it.

<div style="color:black; background-color:white">
<pre><span style="color:blue">&lt;?</span><span style="color:#a31515">xml</span> <span style="color:red">version</span><span style="color:blue">=</span><span style="color:black">&quot;</span><span style="color:blue">1.0</span><span style="color:black">&quot;</span> <span style="color:red">encoding</span><span style="color:blue">=</span><span style="color:black">&quot;</span><span style="color:blue">UTF-8</span><span style="color:black">&quot;</span> <span style="color:blue">?&gt;</span>
<span style="color:blue">&lt;</span><span style="color:#a31515">configuration</span><span style="color:blue">&gt;</span>
    <span style="color:blue">&lt;</span><span style="color:#a31515">system.diagnostics</span><span style="color:blue">&gt;</span>
        <span style="color:blue">&lt;</span><span style="color:#a31515">trace</span> <span style="color:red">autoflush</span><span style="color:blue">=</span><span style="color:black">&quot;</span><span style="color:blue">true</span><span style="color:black">&quot;</span> <span style="color:blue">/&gt;</span>
            <span style="color:blue">&lt;</span><span style="color:#a31515">sources</span><span style="color:blue">&gt;</span>
                <span style="color:blue">&lt;</span><span style="color:#a31515">source</span> <span style="color:red">name</span><span style="color:blue">=</span><span style="color:black">&quot;</span><span style="color:blue">System.Net.Sockets</span><span style="color:black">&quot;</span> <span style="color:red">maxdatasize</span><span style="color:blue">=</span><span style="color:black">&quot;</span><span style="color:blue">1024</span><span style="color:black">&quot;</span><span style="color:blue">&gt;</span>
                    <span style="color:blue">&lt;</span><span style="color:#a31515">listeners</span><span style="color:blue">&gt;</span>
                        <span style="color:blue">&lt;</span><span style="color:#a31515">add</span> <span style="color:red">name</span><span style="color:blue">=</span><span style="color:black">&quot;</span><span style="color:blue">MyTraceFile</span><span style="color:black">&quot;</span><span style="color:blue">/&gt;</span>
                    <span style="color:blue">&lt;/</span><span style="color:#a31515">listeners</span><span style="color:blue">&gt;</span>
                <span style="color:blue">&lt;/</span><span style="color:#a31515">source</span><span style="color:blue">&gt;</span>
                <span style="color:blue">&lt;</span><span style="color:#a31515">source</span> <span style="color:red">name</span><span style="color:blue">=</span><span style="color:black">&quot;</span><span style="color:blue">System.Net</span><span style="color:black">&quot;</span> <span style="color:red">maxdatasize</span><span style="color:blue">=</span><span style="color:black">&quot;</span><span style="color:blue">1024</span><span style="color:black">&quot;</span><span style="color:blue">&gt;</span>
                    <span style="color:blue">&lt;</span><span style="color:#a31515">listeners</span><span style="color:blue">&gt;</span>
                        <span style="color:blue">&lt;</span><span style="color:#a31515">add</span> <span style="color:red">name</span><span style="color:blue">=</span><span style="color:black">&quot;</span><span style="color:blue">MyTraceFile</span><span style="color:black">&quot;</span><span style="color:blue">/&gt;</span>
                    <span style="color:blue">&lt;/</span><span style="color:#a31515">listeners</span><span style="color:blue">&gt;</span>
                <span style="color:blue">&lt;/</span><span style="color:#a31515">source</span><span style="color:blue">&gt;</span>
            <span style="color:blue">&lt;/</span><span style="color:#a31515">sources</span><span style="color:blue">&gt;</span>

            <span style="color:blue">&lt;</span><span style="color:#a31515">sharedListeners</span><span style="color:blue">&gt;</span>
                <span style="color:blue">&lt;</span><span style="color:#a31515">add</span>
                  <span style="color:red">name</span><span style="color:blue">=</span><span style="color:black">&quot;</span><span style="color:blue">MyTraceFile</span><span style="color:black">&quot;</span>
                  <span style="color:red">type</span><span style="color:blue">=</span><span style="color:black">&quot;</span><span style="color:blue">System.Diagnostics.TextWriterTraceListener</span><span style="color:black">&quot;</span>
                  <span style="color:red">initializeData</span><span style="color:blue">=</span><span style="color:black">&quot;</span><span style="color:blue">SshNetTrace.log</span><span style="color:black">&quot;</span>
                <span style="color:blue">/&gt;</span>
            <span style="color:blue">&lt;/</span><span style="color:#a31515">sharedListeners</span><span style="color:blue">&gt;</span>

            <span style="color:blue">&lt;</span><span style="color:#a31515">switches</span><span style="color:blue">&gt;</span>
                <span style="color:blue">&lt;</span><span style="color:#a31515">add</span> <span style="color:red">name</span><span style="color:blue">=</span><span style="color:black">&quot;</span><span style="color:blue">System.Net</span><span style="color:black">&quot;</span> <span style="color:red">value</span><span style="color:blue">=</span><span style="color:black">&quot;</span><span style="color:blue">Verbose</span><span style="color:black">&quot;</span> <span style="color:blue">/&gt;</span>
                <span style="color:blue">&lt;</span><span style="color:#a31515">add</span> <span style="color:red">name</span><span style="color:blue">=</span><span style="color:black">&quot;</span><span style="color:blue">System.Net.Sockets</span><span style="color:black">&quot;</span> <span style="color:red">value</span><span style="color:blue">=</span><span style="color:black">&quot;</span><span style="color:blue">Info</span><span style="color:black">&quot;</span> <span style="color:blue">/&gt;</span>
            <span style="color:blue">&lt;/</span><span style="color:#a31515">switches</span><span style="color:blue">&gt;</span>

    <span style="color:blue">&lt;/</span><span style="color:#a31515">system.diagnostics</span><span style="color:blue">&gt;</span>
<span style="color:blue">&lt;/</span><span style="color:#a31515">configuration</span><span style="color:blue">&gt;</span>
</pre>
</div>



