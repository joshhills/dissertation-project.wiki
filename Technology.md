This page covers the implementation detail of the project.

// TODO: Contents?

### Technologies

// TODO: Add links
 
- Python (with Flask) for hosted microservices
- RabbitMQ for messaging
- Couchbase NoSQL for data storage and querying
- Jupyter with NumPy and Plotly for exploratory data analysis (EDA)
- Docker with Terraform and AWS for cloud deploy infrastructure

### Architecture

The purpose of this architecture is to perform data-mining across multiple sources. When the data has been processed and stored, it will be utilised elsewhere. The system does not need to know about this. It is somewhat bespoke, however I aim to employ best practice. Therefore the requirements of robustness and scalability manifest in logging, error-reporting, redundancy and deployment. These are reflected in the technologies used.

![High level diagrammatic overview of system architecture](https://i.imgur.com/dHVjWWL.jpg)

The design is quite simple; it utilises decoupled layers - client, orchestration, messaging, service and data. The core library is formed of the different services connected using a shared package to simplify data interchange between layers. This is where the model and communication protocols are defined. The services themselves scrape different APIs. As with all systems, there are innumerable ways to do the same thing, and there are many improvements of which I am aware that I am disregarding for the sake of time constraints.

#### Orchestration Microservice

// TODO

#### Client Microservice

// TODO

#### Review Microservice

// TODO

#### Store Microservice

// TODO

#### Update Microservice

// TODO

### How To Run

// TODO

### Useful References

- [Building Microservices with Python (Article)](https://medium.com/@ssola/building-microservices-with-python-part-i-5240a8dcc2fb)

-- 