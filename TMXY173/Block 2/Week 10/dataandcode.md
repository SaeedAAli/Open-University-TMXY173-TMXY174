# Connecting Code and Data

There are four different types of management in terms of how data is stored which can be used to extract and import information

***Internal Data storage** is data that is produced and managed by a systems while it still operates, more importantly it uses variabels arrays, lists
***Client data storage** is used for something on a small scale where only a few customers are able to use an application rather than scaling it- think of it as a way to maintain a local client for a larger system in a community area - few examples of this is when configuring settings on a mobile app or a video game, saving the configs changes you've made
***Enterprise data storage** - Enterprise is something that is used in a production scale where you're able to add data, edit data, searching data and retrieving data / exporting data, think of it as OmniStore and Central Instance from a Work perspective. Examples of this is every modern website, forum, social media and interactive mobile application
***Specialised data storage** - data that is stored for a specific purpose that typically does not fall into the other three categories, examples such as a data caching system where its designed to quickly common human questions without it being overcomplicated



## Data in its Place

When it comes to data, it comes down to knowing which data storage type out of the four is the most acceptable / most effective depending on the software or application that you're using

Internal data is something that is kept within confidence meaning that it's not exposed to other external developers accessing this data, common data structure stuff such as Python is acceptable and we can go even further with SQLite is also sometimes used for more structured data requirement

Client data is dependent on the platform. using Persistent SQLite databases or local db systems are optimised to store client confidential inofrmation, ensuring that client data does not inflate where it causes a problem for user

Enterprise data uses a wide range of formats - more commonly known for DMBS - Database Management system - in terms of running a SQ; Server

Specialisded Data is most commonly stored in Redis databases, such as machine learning server - important data such as checkpoints stored in compressed data files stored by date.
    -> What is redis Redis (short for Remote Dictionary Server) is a super-fast, open-source, in-memory data store used as a database, cache, streaming engine, and message broker. 





# CRUD and REST
The most common purpose of connecting code with a database is to allow other clients to connect to a program in some manner (Like API endpoint, library function) something that allows you to establish alink between your code and Central Instance without having to expose your internal application to the internet for people to see
                -> I.E. This has numerous advantages over simply exposing the database to the network directly, including clear security benefits (as the database cannot be directly accessed and is therefore harder to hack) and the ability to perform any necessary processing and transformations before returning the data.
    

API or commonly referred to as Application Programming Interface is a set of rules and protocols that allows two different software programs to communicate and share data with each other.

* API are typically designed according to an architectural style, and there are several that are very well established and well used within Industry

Some of these include CRUD - well known as Create Read Update and Delete

Create - Add new record to the database
Read - retrieve one or a list of data items from a database, specific a set of criteria
Update - alter one or more record based on a specific set of criteria
Delete - remove one or more record based on a specific set of criteria



