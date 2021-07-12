# Project documentation

This GitHub Wiki describes all important elements of our [AMOS Project 2021](https://oss.cs.fau.de/teaching/specific/amos/). 

We work on a mobile application for a bike storage system. This system can be placed in cities and consists of a Bikenest Cage and Bikespots in which customers can place their bikes. The goal of our project is a working prototype including the frontend application that is used to book a bikespot and access the Bikenest, the backend system that handles all of the data storing/access for the frontend and communicates with the Bikenest hardware, and a server running on a Raspberry Pi that will handle the serial RS232 connection to the actual hardware functionalities.

This documentation will describe the system (focusing on documentation for developers) and the user (focusing on documentation for endusers and system administrators). It consists of the following chapters (see also table of contents on the right):

## User Documentation
In the [user documentation](https://github.com/amosproj/amos-ss2021-bike-nest/wiki/User-Documentation) you will find information about the general app handling.

## Build / Deployment Documentation
Here you will find information about how to build the Frontend and Backend and as soon as available also deployment instructions.

- [Backend Instructions in README.md](https://github.com/amosproj/amos-ss2021-bike-nest/tree/main/Backend/README.md).
- [Frontend Instructions in README.md](https://github.com/amosproj/amos-ss2021-bike-nest/blob/main/code/readme.md).
- [Raspi Instructions in README.md](https://github.com/amosproj/amos-ss2021-bike-nest/tree/main/raspi-server/README.md)

## Technical Documentation
To get a quick overview of the entire system architecture, take a look at [this interactive C4 architecture](https://raw.githack.com/amosproj/amos-ss2021-bike-nest/main/Deliverables/media/Architecture%20C4%20Model.html). You can navigate back and forth in the architecture by clicking on the individual system components.

The detailed technical documentation can be found [on the separate wiki-page](https://github.com/amosproj/amos-ss2021-bike-nest/wiki/Technical-Documentation). 