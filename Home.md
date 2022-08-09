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

- Prometheus server: the main Prometheus server which scrapes and stores time series data

- Client libraries: client libraries for instrumenting application code

- Push gateway: The Prometheus Pushgateway exists to allow ephemeral and batch jobs to expose their metrics to Prometheus. Since these kinds of jobs may not exist long enough to be scraped, they can instead push their metrics to a Pushgateway. The Pushgateway then exposes these metrics to Prometheus.

- Exporters: special-purpose exporters for services like HAProxy, StatsD, Graphite, etc.

- Alertmanager: an alertmanager to handle alerts

![ARCHI](https://user-images.githubusercontent.com/73253004/183666181-9d4e2953-f38d-46ec-bc9f-9d7b889424cf.png)


HOW PROMETHEUS WORKS : 

- Prometheus collects data in the form of time series. The time series are built through a pull model

- The Prometheus server queries(scrape) a list of data sources (sometimes called exporters) at a specific polling frequency

- Prometheus data is stored in the form of metrics, with each metric having a name that is used for referencing and querying it

- Prometheus stores data locally on disk, which helps for fast data storage and fast querying but ability to store metrics in remote storage.

- Each Prometheus server is standalone, not depending on network storage or other remote services.

WHY GRAFANA : 

According to GrafanaLabs, Grafana is an open-source visualization and analytics software. No matter where your data is stored, it can be queried, visualized, and explored. In plain English, it provides you with tools to turn your time-series database (TSDB) data into beautiful graphs and visualizations

Companies use Grafana to monitor their infrastructure and log analytics, predominantly to improve their operational efficiency. Dashboards make tracking users and events easy as it automates the collection, management, and viewing of data.










