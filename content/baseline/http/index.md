---
title: "HTTP"
weight: 8
port: "80/tcp"
---

## Understanding HTTP

In this section, I will be covering the general use for HTTP and how the technology functions.

HTTP facilitates the ability for a client and server to talk over port 80 which would allow them to exchange resources such as HTML documents. This has extended further to other types of formats such as zip files, and executables.

Within standard HTTP communications, it is very common to see things such as GET, and POST requests. These functions, or HTTP methods allow HTTP to specify specific actions such as accessing a resource “GET”, or uploading a file to a server “POST”.  Within the examples below, you will notice you can clearly see the underworkings of HTTP due to the cleartext nature of HTTP. As opposed to its secure relative, HTTPS, we can see various HTTP headers and information.

In the example below, you will see two different scenarios which are extremely common.

![standard http get request](images/standard-http-get-request.webp)

HTTP also heavily utilizes response code to indicate to the client whether the request HTTP method was successful.  In this instance, you can see get requests followed by a HTTP response code 200 ok, confirming the successful access to the resource. You can also see a not found HTTP response code of 404 when trying to obtain the favicon.ico.  In the next section, we will see the results of an HTTP POST method.

![full post request](images/full-post-request.webp)

![webshell upload http stream view](images/webshell-upload-http-stream-view.webp)

Based on the wireshark capture here, we have a good amount of visibility into the request. We can see the source IP, the HTTP method, the HTTP response code, and the clear text contents of the file that was uploaded “webshell.txt”.  If you did not have a wireshark capture of this and still wanted to identify this type of information on your server, in this case I will be consulting the /var/log/apache2/access.log entries to identify the activity similar to the above.

![apachelogs](images/apachelogs.webp)
