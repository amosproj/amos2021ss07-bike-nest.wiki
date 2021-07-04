# Technical Documentation 

The overall system works as follows: 

A user uses the mobile app (*React Native*) to make use of the Bikenest services. The mobile app communicates with the backend technology (*Spring Boot APIs*) and is able to (un)lock the Bikenest cage and its Bikespots. 

<p align="center">
<img src="https://github.com/amosproj/amos-ss2021-bike-nest/blob/main/Deliverables/media/Architecture%20C4%20Model-Level%201%20System%20Context.svg" width="500px" />
</p>

The whole architecture can be found here as an [interactive C4 model](https://raw.githack.com/amosproj/amos-ss2021-bike-nest/main/Deliverables/media/Architecture C4 Model.html).

## Software Architecture

### Overview and background

As already described we develop an end-user app that allows customers to rent a secure parking space for their bikes. One of the most important parts here is the communication with the lock and sensor mechanism which is not a software product, but a hardware product developed by our project partner. \
All-in-all a frontend is needed with which the user is able to interact with the backend and the Bikenests and is based on React (Expo). The backend orients itself somewhat to a microservice architecture and is based on Spring Boot. The lock and sensor has to be accessed via [KNX](https://en.wikipedia.org/wiki/KNX_(standard)). The communication between the backend and the KNX protocol is established via a Raspberry Pi.

### Architecture & Design Principles
#### Backend
The Backend is built in a Microservice Architecture style with Spring Boot. Currently there exist five different Services:
- Bikenest Service (handles all the Information about Bikenests like their Names, GPS Coordinates or the information about booked spots
- Booking Service (handles everything relevant for booking a bikespot and accessing the bikenest)
- Usermanagement Service (stores information about the user and provides authentication mechanisms)
- Payment Service (stores payment information)
- API Gateway (forwards requests to the other services)

All of the Spring services are structured similiar (except for the API Gateway):
They have their own database (that is contained inside a docker container), requests are processed in Controller classes while the BusinessLogic is handled by service classes. Spring makes heavy use of dependency injection with so called beans. A lot of configuration is made via Java Annotations.
The Services itself are also containerized with docker for ease of deployment.

##### Cross-cutting concerns

- Authentication is done via JWT (JSON Web Tokens), these contain a payload (in our case the user id, name, email and role) and is signed using a private key. Usually this means, a service would retrieve the given JWT from the Authorization Header in the HTTP Request and validate that it has not been changed with the private key. In our microservice architecture, the Usermanagement service contains the functionality to validate and create a JWT. In the API Gateway we use a Filter that processes every request, checks the Authorization header and if there is a JWT present, it will send the JWT for validation to the Usermanagement service. If the JWT is indeed not valid, the request is just forwarded without the Authorization Header. All of the services also have another Filter that processes all requests, but these filters use the JWT if it is present in the Authorization Header without validating it again. For every service the controller methods then have the full access to the payload of the JWT. Since the JWT contains the unique id of the user, all data inside the databases is linked to user ids.
- Inter Service Communication is done via FeignClients. These are defined in a common gradle project, than is included by every microservice. The FeignClients allow accessing endpoints of the other microservices. Some controller endpoints should only be consumed by other services (for example the endpoints that free and reserve Bikespots). These will expect that the Role of the Accessor is **Service**. Basically the FeignClients just send the Header Authorization: SERVICE that will be recognized by the Filter of the microservices. The API Gateway of course strips away such Authorization headers.

#### Frontend 
The frontend is combined in the `App.js` which nests all different screens into one NavigationContainer. That allows to separate all different screens into the `screens` folder. Therefore, each screen has its own `.js` file, e.g. `FindBikeNestScreen.js`. \
Some of the elements that build up those screens are reusable. That is why we created reusable `components` in the corresponding folder, e.g. `BikeNest_Button.js`. Furthermore, the `styles` folder includes all general style definitions for colours or e.g. headlines. 

### Diagrammatic representation of the solution. 
The best way to get an overview over the whole architecture is to use this [interactive C4 model](https://raw.githack.com/amosproj/amos-ss2021-bike-nest/main/Deliverables/media/Architecture%20C4%20Model.html) representation.

### Testing
There are unit and integration tests for the Backend. They are part of each service in the corresponding `test` folder. At the current stage they are not very matured. Nevertheless, we already use GitHub Actions to automate the tests after each commit. 

### API Documentation
coming soon