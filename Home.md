# HTCPCP Implementation Report
### - Pranav Gade, Nehal Sharma, Priyanshu Upadhyay, Manasvi Agrawal

## Introduction

We have implemented a client and server conforming to [RFC2324 HTCPCP/1.0 (Hyper Text Coffee Pot Control Protocol)](https://datatracker.ietf.org/doc/html/rfc2324).

The RFC was originally intended to be an April Fools' joke, but Error 418 (I'm a teapot) has gained popularity as a classic easter egg in developer circles, so we decided to implement a server and a client conforming to this protocol to communicate. 
The server will have several classes(pot, coffee pot, tea pot) modeling real-world entities. And the client is used to send commands (start/stop for brewing the coffee) to the server using HTCPCP/1.0. Depending on the server state(coffee pot/tea pot), the server will respond accordingly to the client (success/error, etc).

## Requirements:
- [A Web Server](https://github.com/pranavgade20/htcpcp-impl/wiki/Requirement:-A-Web-Server)
- [Deploying Multiple Instances of the Server](https://github.com/pranavgade20/htcpcp-impl/wiki/Requirement:-Deploying-Multiple-Instances-of-the-Server)

## Technologies Used
All the major technologies used are listed below, and a detailed document dictating the detailed use case can be found on further pages in the documentation.
- CPP/C
- CMake
- CTest
- Kubernetes
- Docker
- Git

## Future Scope
As the scope of future developments in this project, there can be several additions such as the development of a GUI client for ease of use, increasing the number of available additions and extending support towards IoT devices, and further improving documentation.
Detailed analysis can be found on further pages in the documentation.
