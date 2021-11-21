In this project we aim to use the **MERN** stack - MongoDB, Express, React, Node.js - Stack to build our complete web application.

![](https://i.imgur.com/Z8P4okY.png)

**MongoDB**

MongoDB is a document-oriented database which stores data in JSON-like documents with dynamic schema. It means that records can be stored without worrying about the structure of the data, it is similar to that of a JSON object. MongoDB is a NoSQL database, so we need to understand when and why we need to use this type of database in creating this application and how it can be beneficial. MongoDB is preferred when users want to deal with a large volume of data to give a high performance output.  If we ever want to insert thousands of records in a second, then MongoDB is the best choice. It is also very easy to horizontally scale a mongoDB cluster as it is schema less and can be handled directly by the application

It has its advantages over other databases such as it has a very high level for scalability and understanding, easy for the users to initialize and interact with. Performing load balancing on a cluster of mongoDB is pretty easy with the help of Sharding. It further scales the database horizontally when sharded. It is also platform independent and can be used by multiple platforms and languages available across the domain. 

**Express**

Express is one of the most popular Node.js frameworks because it requires minimal setup to initialize an application or an api. It is extremely fast and undoubtedly fulfills all the use cases that are required by a server. It doesn’t enforce any set of rules for the API to be built, which means the developer is in control of the design as well as implementation of the API and can be made in any way required. Express lets the developers build a single page, multi-page and hybrid web and mobile applications. It comes with the default template engine, Jade which helps to facilitate the inflow of data into a website structure and supports other template engines. It supports MVC (Model-View-Controller), a very common architecture to design web applications.
It is cross-platform and is not limited to any particular operating system and leverages Node.js single threaded and asynchronous model [3]. Once the database is queried, that’s where we use our node.js and express to create REST api calls and initialize a server that can host the server locally on a port. 

Express also allows the developers to create middlewares, which allows to use multiple packages and gives rise to the microservice architecture as it can allow to bundle multiple microservices using express middleware and integrate them into one final product. 

**React**

React.js is an open source library for javascript that is used specifically for building single-page applications, which is our main purpose in our project. As we want the user to have a seamless experience and not have to move to different pages rather let them route through different pages. React allows developers to create extensively large web applications that allows to dynamically render data and update data without the need of reloading the page. React is supposed to be fast, scalable and simple. It works only on user interfaces in the application. This corresponds to the view in the MVC template. It can be used with a combination of other JavaScript libraries or frameworks. The role of React is to execute HTTP requests. With React, the developers make Ajax calls. This allows them to initialize dynamic data downloading without need of reloading the pages. As a result, the web application is made to be a lot faster than average.


React has a lot of benefits as it is a declarative and simple library for javascript. It is mostly component based which makes it very easy to make the codebase abstract and modular. It furthermore supports server-side rendering and is scalable. 

**Node.js**

Node.js has one of the largest growing communities in the past years and has gained a lot of popularity because of its simplicity and easy to use structure. It provides easy access to creating a backend server and api to connect the frontend to the backend. Furthermore it makes it super easy to query databases. It helps in creating Real-time applications that can ensure great speed and performance. One of the most common use cases for Node.js is to use real-time messaging. The environment is known to handle a high number of requests at the same time when used correctly. One of the main reasons why Node.js is so famous is because unlike other backend frameworks or languages, it massively allows scalability when it comes to high peak loads Node.js works perfectly, this use case is super important for us as we want our applications to handle as many requests as possible in any given minute without the user experiencing delays else it will create a disliking by the users as our application will not be that efficient. 

Node allows to communicate well with databases and perform crud queries on the applications, it also allows server side rendering for web applications with web applications. 

**CSS**

Once the communication between frontend and backend technologies are complete. The frontend design such as the CSS is added to the system which makes the UI/UX better. This will allow our application to attract more users, as the UI/UX is what the end users see and it has to be seamless as the user won’t opt for a service which is tremendously hard to use and has a lot of flaws in design. 

**React Native**

Once our desktop application is complete, we will focus on our mobile applications as the users will be most frequently using it from their mobile devices rather than their web application. This gives us the opportunity to use a mobile application development framework called React Native. It provides a slick, smooth and responsive user experience and interface while reducing the time for the user. It is super fast and cheap as it is built on the syntax of react so the learning curve in terms of syntax is pretty easy and the ability to transition code is also manageable. 

React Native is one of the fastest growing mobile application development languages which allows seamless integration with the backend with mongoDB. Another major advantage for using React Native is that using just one platform we will be able to deploy mobile applications for all the os be it ios or android.
