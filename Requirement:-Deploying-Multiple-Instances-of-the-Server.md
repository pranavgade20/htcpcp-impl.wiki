After the webserver is written, we need to host it in some way. We decided to use kubernetes for two reasons:
1. Its declarative interface makes scaling, adding, and removing instances very easy. This especially makes sense in this case, as we might want to add, remove, or replace pots depending on dynamic requirements.
2. Nginx ingress controller manages routing and security very well. So, we do not have to worry about malformed requests, overloading, and path verification.

While satisfying this requirement, we also created a docker container. To keep it's size down, we used the `scratch` base image. Since this image contains practically nothing, not even standard libraries like libc, we are creating a static linked binary.