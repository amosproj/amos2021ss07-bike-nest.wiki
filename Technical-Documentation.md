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
The backend is structured somewhat like a microservice architecture. Therefore, different types of logic are divided in different services. For example there is a Bikenest service, booking service and usermanagement service. \
Using the example of the Bikenest service the backend structure will be elaborated:
The service consist of a controller, which defines API-endpoints, like e.g.: `bikenest/all` which the frontend is able to call. The controller itself handles the communication to a database if it is necessary. For example the `bikenest/all` endpoint queries the Bikenest database to return all existing Bikenests to the frontend so that it can show them to the user. Thus, those backend services not only consist of a controller, but also databases and if necessary their database controllers.

On top of those services is the **API Gateway** which routes all requests to the corresponding service. Its goal is therefore to have a single entry point for the backend. It also makes sure that requests are authorised by communicating with the usermanagement service. 

Each service and each database is build into separate Docker containers. They share one network with the API Gateway. Thus, the API Gateway is able to communicate with all backend services.

#### Frontend 
The frontend is combined in the `App.js` which nests all different screens into one NavigationContainer. That allows to separate all different screens into the `screens` folder. Therefore, each screen has its own `.js` file, e.g. `FindBikeNestScreen.js`. \
Some of the elements that build up those screens are reusable. That is why we created reusable `components` in the corresponding folder, e.g. `BikeNest_Button.js`. Furthermore, the `styles` folder includes all general style definitions for colours or e.g. headlines. 

### Diagrammatic representation of the solution. 
The best way to get an overview over the whole architecture is to use this [interactive C4 model](https://raw.githack.com/amosproj/amos-ss2021-bike-nest/main/Deliverables/media/Architecture%20C4%20Model.html) representation.

### Testing
There are unit and integration tests for the Backend. They are part of each service in the corresponding `test` folder. At the current stage they are not very matured. Nevertheless, we already use GitHub Actions to automate the tests after each commit. 

### API Documentation
coming soon