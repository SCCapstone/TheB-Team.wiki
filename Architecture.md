### Languages
We plan to use html, javascript, and CSS.
### Framework
We have started and plan to continue to use Vue to make organization easier with javascript, html, and CSS
### Libraries
We plan to use Vuetify to help with UI design
### Services
We have started and plan to continue to use Firebase for cloud data and Firebase authentication for user accounts
### API
We are thinking about using Openrouteservice and Leaflet for GPS features
### Package Manager
We have started and plan to continue to use NPM for easy access to wide variety of libraries
### Work Distribution
Brandon Carter - map and gps function through the listed API's

Cody Haigler - map and gps function through the listed API's

Evan Kitten - state by state fee calculator functionality

Liam Olson- organizing database function and integration with the rest of the app

Brandon Torres - UI/UX design
### Deployment
We are thinking about using Amazon Web Services
### Virtual Machines
As of right now, we are not using virtual machines or containers for development or deployment
### SPA or Traditional
We plan on having our webapp be traditional
### URLs
[www.geofee.com](https://github.com/SCCapstone/TheB-Team/wiki/Design#home-page-and-log-insign-up-page)

[www.geofee.com/loginsignup](https://github.com/SCCapstone/TheB-Team/wiki/Design#home-page-and-log-insign-up-page)

[www.geofee.com/calculator](https://github.com/SCCapstone/TheB-Team/wiki/Design#calculator-page)

[www.geofee.com/rulesregulations](https://github.com/SCCapstone/TheB-Team/wiki/Design#rulesregulations-page)

[www.geofee.com/gps](https://github.com/SCCapstone/TheB-Team/wiki/Design#truck-details-route-details-and-gps-page)
### Views of our app
![home](https://user-images.githubusercontent.com/55719532/136713134-237fd2f2-fe2a-4deb-a49c-da7a96e68786.png)

![log_in_sign_up](https://user-images.githubusercontent.com/55719532/136713213-c3815eb8-fc1f-474b-8a29-ec22019414d4.png)

![calculator](https://user-images.githubusercontent.com/55719532/136713296-68a8afde-1aa7-46c4-ae1c-808104092cda.png)

![rules_regulations](https://user-images.githubusercontent.com/55719532/136713635-b9852f94-b366-4e71-a927-d4b19a9dd883.png)

![gps](https://user-images.githubusercontent.com/55719532/136713876-03298cbe-dce3-4655-aee9-137b0a4d5442.png)
### Database Schema/Common Queries
The tables below show the different attributes and common queries for Users and Regulations. The primary keys for Users and Regulations are id and state respectively. For users the type will indicate whether or not the user is able to edit the regulations table. The Regulations table will be used by the calculator to find what the state by state cost is for any given route.
![tables](https://user-images.githubusercontent.com/76550761/137651936-167a8873-3368-462c-a81b-b7d9d9ff21ff.png)