                                                              ARTICAL


# WHAT IS OBSERVABILITY : 

In IT and cloud computing, observability is the ability to measure a system’s current state based on the data it generates, such as logs, metrics, and traces.

Observability relies on telemetry derived from instrumentation that comes from the endpoints and services in your multi-cloud computing environments. In these modern environments, every hardware, software, and cloud infrastructure component and every container, open-source tool, and microservice generates records of every activity. The goal of observability is to understand what’s happening across all these environments and among the technologies, so you can detect and resolve issues to keep your systems efficient and reliable and your customers happy.


# WHAT ARE METRICS : 

In layperson terms, metrics are numeric measurements. Time series means that changes are recorded over time. What users want to measure differs from application to application. For a web server it might be request times, for a database it might be number of active connections or number of active queries etc.

Metrics play an important role in understanding why your application is working in a certain way. Let's assume you are running a web application and find that the application is slow. You will need some information to find out what is happening with your application. For example the application can become slow when the number of requests are high. If you have the request count metric you can spot the reason and increase the number of servers to handle the load. 

# WHY PROMETHEUS : 

Prometheus is an open-source systems monitoring and alerting toolkit originally built at SoundCloud. Since its inception in 2012, many companies and organizations have adopted Prometheus, and the project has a very active developer and user community. It is now a standalone open source project and maintained independently of any company. To emphasize this, and to clarify the project's governance structure, Prometheus joined the Cloud Native Computing Foundation (CNCF) in 2016 as the second hosted project, after Kubernetes.

# PROMETHEUS ARCHITECTURE : 

A typical monitoring platform with Prometheus is composed of multiple tools:

## Prometheus server : 

The server is the brain of any web or mobile application. Prometheus server does the same for Prometheus services or clusters. It collects multi-dimensional data in time series and then analyzes and aggregates the collected data. The process of collecting metrics is called scraping. 

The Prometheus server automatically pulls metrics from the targets; hence the user does not need to push metrics for analysis. This eases the client’s task to a great extent because pushing metrics every time is tedious. The only thing you have to do is to expose metrics such that Prometheus can access them. You just need to create an HTTP endpoint with /metrics, which returns the complete set of metrics.

## Client libraries: 

Client libraries are generally available for all of the major programming languages. In response to HTTP requests, client libraries take care of the details such as safety of the threads, bookkeeping, and the format of Prometheus text exposition. Since metrics-based monitoring does not monitor individual events, the more events you have, the more client library storage you use.

## Push gateway :

The Prometheus server alone would not scrape all kinds of metrics; some require extra mechanics. Prometheus Gateway is the intermediary source used for metrics from those jobs which can not be scraped by usual methods. There are certain drawbacks to using Prometheus Gateway blindly:

- When you are opening multiple instances through a Prometheus Gateway, It creates a point of failure and can be a bottleneck.
- You could not use Prometheus automatic instance health monitoring.
- The push gateway always exposes the data collected to the Prometheus for any reason,  and we can not delete that information manually from the Gateway’s API.

## Exporters: 

Prometheus targets represent how Prometheus extracts metrics from a different resource. In many cases, the metrics are exposed by the services themselves, such as Kubernetes. In this case, Prometheus collects metrics directly. But in some instances, like in unexposed services, Prometheus has to use exporters. Exporters are some programs that extract data from a service and then convert them into Prometheus formats.

## Alertmanager: 

Alertmanager is responsible for managing the alerts sent by the clients. It checks for supplication, groups the signals, and routes them to the correct application like email, Pagerduty, Opsgenie, etc. It also checks for when it should keep alerts off and when not. 



![Prometheus-Server_Chart](https://user-images.githubusercontent.com/73253004/184132810-70d83ab7-a698-4e7d-b730-2d721ccb4a75.png)

# HOW PROMETHEUS WORKS : 

- Prometheus collects data in the form of time series. The time series are built through a pull model

- The Prometheus server queries(scrape) a list of data sources (sometimes called exporters) at a specific polling frequency

- Prometheus data is stored in the form of metrics, with each metric having a name that is used for referencing and querying it

- Prometheus stores data locally on disk, which helps for fast data storage and fast querying but ability to store metrics in remote storage.

- Each Prometheus server is standalone, not depending on network storage or other remote services.

# WHY GRAFANA : 

- According to GrafanaLabs, Grafana is an open-source visualization and analytics software. No matter where your data is stored, it can be queried, visualized, and explored. In plain English, it provides you with tools to turn your time-series database (TSDB) data into beautiful graphs and visualizations

- Companies use Grafana to monitor their infrastructure and log analytics, predominantly to improve their operational efficiency. Dashboards make tracking users and events easy as it automates the collection, management, and viewing of data.

- Grafana allows you to query, visualize, alert on and understand your metrics no matter where they are stored. Create, explore, and share dashboards with your team and foster a data driven culture.




Monitoring 

Monitoring is a crucial feature for any successful company in a disputed market. It allows companies to understand application and user behavior quickly, identify bugs, and scale an application due to usage as needed. Due to the increasing number of services running in a distributed manner, observability tools have become important for dev (and DevOps) teams as systems became too hard to be monitored manually. 

principe et objectif du monitoring :  

  

Computer systems are vital to the operations of any sized company. 

Monitoring these important systems is extremely important and is a key component of any computer system.  Monitoring a computer system typically includes installing management software on a device that sends alerts to a System Administrator about any issues that the device may be experiencing.  While the sheer importance of these systems is worth monitoring alone, security, data gathering and proactive response are additional reasons why to monitor a computer network. 

  

How is a good monitoring system helping your company? 

  

These are the benefits that come from a good monitoring service: 

1. Monitoring devices and systems improves the use of the hardware of your company 

Through the control of its good operation, an it monitoring system allows you to take advantage of all your hardware resources. 

If, for example, a computer or any device is not working properly, the monitoring tool will detect it, give notice of it and then, it will be repaired or replaced. 

That decision is not going to happen unless IT managers know that a device or computer is failing. 

  

3.IT monitoring improves your customer service and corporate image 

By avoiding falls in the service and minimizing the time of resolution, the overall customer service will be improved. 

 

 

 

 

  

4. Systems monitoring saves time on controlling your infrastructure 

As the monitoring system will take care of your infrastructure, you will be able to spend your resources in a more efficient way. 

Your qualified staff will be able to devote more time to other tasks, knowing that, if a problem arises, you will receive the corresponding alerts. 

  

Most common features of a monitoring system: 

1. Real time analysis 

A good system will offer a continuous monitoring, which has no delays, or at least those delays are minimum. 

  

2. System alerts 

Once a particular event happens, a notice, which will reach the right people, will be generated. 

  

Alerts can normally be configured so that the event that triggers them can be chosen by its owner. 

  

4. Visual data and graphic display 

In order to facilitate the analysis of the data provided, monitoring tools need to create graphs with the data provided. 

  

These graphs will be preferably friendly and easy to understand, so their key users and responsables can understand data as it comes. 

  

8. User-type based profiles 

In all kinds of companies, even smaller ones, not all the roles must been able to access all data. 

The data access must be defined by each user, depending on the permissions available for them. 

 

 

What is Prometheus? 

Prometheus is an independent open-source tool for monitoring and maintaining your application. SoundCloud initially developed the tool, and due to adoption by several organizations after 2012, it has fostered a very active developer and user community. Later in 2016, it joined the Cloud Native Computing Foundation as a second-hosted project after Kubernetes. Currently, it is independent and not owned by any company. 

There are various tools for monitoring software, but Prometheus is definitely a favorite tool for monitoring different metrics for your application. It allows you to collect metrics, process, filter, aggregate, and finally represent them in a human-readable format. In Prometheus, your whole project is centralized, and you can control the application from a single server and view the metrics on an HTTP endpoint on your web browser. 

Although you can use Prometheus for any application, people mainly use it for the Kubernetes application because many features of Prometheus perfectly match with Kubernetes. For example, multi-dimensional data, the format of metrics and service discovery, etc. Hence most of the Kubernetes application is monitored using Prometheus. 

 

 

 

 

 

 

 

 

 

 

 

 

 Why Use Prometheus for Kubernetes Monitoring? 

Prometheus is a common choice for Kubernetes monitoring, because it was built for a cloud-native environment. Here are several key benefits of using Prometheus to monitor Kubernetes workloads: 

Multidimensional data model – The use of key-value pairs creates a similarity to how Kubernetes uses labels to organize infrastructure metadata. This similarity ensures time-series data can be collected and analyzed accurately by Prometheus. 

Accessible format and protocols – Prometheus enables easy and simple exposure of metrics. It ensures metrics are human-readable and can be published via standard HTTP transport. 

Service discovery – Prometheus server periodically scrapes targets. Services and applications do not have to constantly emit data—metrics are pulled, instead of pushed. Prometheus servers can employ several techniques to auto-discover scrape targets. You can, for example, configure the servers to filter and match container metadata. 

Modular and highly available components – Composable services are responsible for performing metric collection, graphical visualization, alerting, and more. Each of these services support sharding and redundancy. 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

Prometheus architecture : 

Prometheus server 

The Prometheus server is where the data is stored, with many nodes to scale the influx of data “received.” Applications don’t send data to Prometheus; it is Prometheus that pulls data from the monitored systems. Of course, not all apps are well suited for a pull scheme, so it is possible to create a push gateway to serve as an intermediate service. The push service can also be used for a short-lived process like a serverless application, which is created and destroyed too fast to be discovered by the server without having its data pushed. 

Targets 

Prometheus targets represent how Prometheus extracts metrics from a different resource. In many cases, the metrics are exposed by the services themselves, such as Kubernetes. In this case, Prometheus collects metrics directly. But in some instances, like in unexposed services, Prometheus has to use exporters 

 

Metric Types 

The client libraries of Prometheus offer four core types of metrics. However, the Prometheus server does not currently save these metrics as different data types. Instead, it flattens all information into an untyped time series. 

Counter 

This is a cumulative metric. It represents a single monotonically-increasing counter, and its value can either increase or be reset to zero on restart. 

There are several use cases that suit counter metrics. You can, for example, use it to represent the number of served requests, errors, or completed tasks. You should never use counters to expose values that can decrease, like the number of running processes. 

Gauge 

This metric represents one numerical value, which can arbitrarily go down and up. A gauge is often used to measure values like current memory usage or temperatures. 

Histogram 

A histogram samples observations, such as request durations or response sizes. It then counts the observations in a configurable bucket. A histogram can also provide a total sum of all the observed values. 

Summary 

A summary can sample observations, such as request durations and response sizes. Additionally, it can provide a total count of the observations as well as a total sum of all observed values. It can calculate configurable quantiles over a sliding time window.










