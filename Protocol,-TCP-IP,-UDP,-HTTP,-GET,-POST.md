## Protocol

* Protocols allow applications to communicate across a computer network
* Application layer protocols on the WWW follow the TCP/IP protocol or OSI model. 
* There are a lot of protocol standards that enable standard communications between layers of a network or across networks. 

### Protocol Examples

Some examples of the early protocols that are still popular today:
*   Remotely login to a host computer: Telnet
*   Transfer files: File Transfer Protocol (FTP)
*   Support electronic mail transport: Simple Mail Transfer Protocol (SMTP)

* A new protocol you may have heard of used to buy and trade cryptocurrency; Bitcoin, it's a protocol! 

## TCP IP

* Transmission Control Protocol/Internet Protocol (TCP/IP) is another standard computers can use to communicate on a network
* TCP has built-in error checks and can guarantee data is delivered in the order it was sent. 
* Used when applications need to communicate reliably and speed is a secondary concern
* TCP is the ideal protocol for transferring information like still images, data files, and web pages that need a guaranteed and reliable delivery
* TCP is slower than a protocol like UDP
* BitTorrent applications are TCP/IP and built on open-source uTorrent protocol 

## UDP

* User Datagram Protocol (UDP) is a simple, connectionless protocol where error-checking and recovery services are not required. 
* With UDP, there is no overhead for opening, maintaining, or terminating a connection; data is continuously sent to a recipient, even if they are unable to receive it  
* UDP is commonly used in distributed gaming where speed is essential

## HTTP 

* Hypertext Transfer Protocol is a widely used, unsecured application tier communication protocol for distributed hypermedia
* An HTTP request has three parts; a request, header, and body
* An HTTP response has three parts; a status, header, and body
* If you are communicating with an HTTP URL be careful as this is not a secure communication

## HTTPS

* Essentially identical to HTTP but secured using TLS (SSL) encryption
* Remember that just because the URL is HTTPS does not mean you can trust the content or site you are communicating with

### HTTP GET

* An HTTP GET request should only be used to receive data and not modify data.
* HTTP GET is idempotent which means it does not modify data 
* HTTP GET URL can be cached by a browser and referenced later and is expected to keep returning the same result

### HTTP POST

* An HTTP POST method requests a server to create a resource. 
* POST is non-idempotent which means multiple requests can and likely will have different effects.
* If you want to change data you can use any one of the HTTP POST, PUT, PATCH or DELETE methods.

This example performs an HTTP POST to login to a website with username and password
```
curl -X POST http://www.mywebsite.com/login/ -d 'username=myusername&password=mypassword'
```
