# Observability Engineering - Instrumentation

## Table of Contents

## Abbreviations

- **Dev** - Development
- **Ops** - Operations
- **BI** - Business Intelligence
- **RCA** - Root Cause Analysis
- **SDLC** - Software Development Life Cycle
- **SRE** - Site Reliability Engineering

## Overview

## Definition

Instrumentation is the ability to obtain system state comprehension using explicit code added to emit data values. This is analogous to the setup of sensors and meters in physical products such as automotives, robots, city planning that collects essential data values capable of describing the internal state of the product.

The choice of writing code to collect data values and the respective data values themselves describing a given feature or a given unit of work varies as per project scope and use cases. Various dimensions can be adopted to collect and emit relevant context as per feature, infrastructure, user experience, operators etc. Although the analogy conveys the meaning to rely more on numeric indicators, developers responsible for software systems must primarily focus on contextual and elaborate data values since numbers do not paint the full picture of software system states. Absence of instrumentation creates huge problems for development teams by restricting their ability to obtain relevant context on system state conditions and performance, thereby missing out on accurate diagnosis of feature adoption and production incidents.

### Three pillar model

Older software systems have relied on the three pillar model for the longest time when software system states were relatively simple to understand and diagnose leading to the adoption of the same model for storing telemetry due to convenience and industry experience. But obtaining observability with the three pillar model has to be expounded to ensure modern software systems with increasing system complexity and business agreements are covered with the right context since the three pillar model does not enable developers to collect and store essential telemetry data. Each pillar has the corresponding contribution to code instrumentation :

- Logs : represents discrete units of work within the application at a specific time. Capable of providing context on that particular unit of work behaviour and characteristics
- Metrics : represents a numeric measurement on a system over a period of time. Capable of providing aggregate view on overall system performance
- Traces : represents the journey of a single request as it transits inside the system. Capable of providing end to end visibility into complex operations between services

Along with the standardized three pillar model, development teams in older software projects also had to rely on proprietary agents and libraries for instrumentation creating vendor lock-in. This was identified as a huge bottleneck for ensuring high software quality along the reliability and observability facets. As such, an open source project was launched called OpenTelemtery that made it convenient and efficient for development teams to instrument code using open source APIs and libraries while providing flexibility to vendor choice for telemetry backend storage. Either multiple backend storages could be configured or a single backend storage with minimal overhead on any future vendor switch requirement.

OpenTelemetry introduced the ability to collect auto instrumentation for common software operations that are believed to apply for any software project while also providing the ability to add custom instrumentation for the specific use cases.

### Instrumentation type

With the emergence and adoption of OpenTelemetry as standard for instrumentation in software projects, the type of instrumentation got divided into two categories

- Auto instrumentation : capable of covering broad common operations within an application such as HTTP request, database query, communication with external vendors. But this only provides coverage for technical operations in the lowest common denominator due to its generability. It provides the necessary breadth of coverage across the code base and provides insight into how the code base is perceived as per technical category. Analogous to the skeleton of a system.

- Custom instrumentation : capable of covering business operations in service layers, cron jobs, router logic. Engenders application insights in telemetry for business agreement and user experience. It provides the necessary depth into the existing coverage from auto instrumentation setup and depends significantly on the business requirements. Customizing instrumentation is also about what to take away from a large volume of auto instrumented data as more experience and insights is gained by the developer team. Analogous to muscles over the skeleton of a system.

## Custom instrumentation strategy

Just as every code base expands into a collection of sophisticated interrelations between services along with an adherence to high design quality standards, so does instrumentation require continuous revision and evolution of what needs to be instrumented and to what extent in order to ensure the collected telemetry enables observability in system state. Increasing understanding of user experience, system performance, production incidents provide new perspectives on how the custom telemetry attributes should be measured and collected.

Ownership of how custom instrumentation should be collected needs to reside in the hands of every developer in the project due to their adequate familiarity and intimate closeness to developer intent of features. The details of the attributes along with the critical path in the source code can be decided with their own agency. However, organizational standards and conventions can be set in place in order to not force everyone to become an expert in observability. An outline of decision choices that can be an organizational convention is

- New features : decisions to be taken on crucial aspects of feature to be developed and therefore instrumented
- PR review : decision to be taken on sufficient level of instrumentation
- Incident resolution : decision to be taken on gaps identified during analysis

The primary approach to building a long term strategy is to focus on the singular goal - being able to describe why the internal system state gets into a particular condition. All contextual attributes must be capable of a deep intricate level of explanation. This singular goal can be divided to two lines of action plans:

- Critical functions : services that determine the core aspects of the business operations of the product. These need to be instrumented thoroughly with high priority to ensure an exhaustive set of questions be answered seamlessly without obstructing business operations in production.
- Error codes : Application error codes pertaining to service layer and business logic needs to be collected during service failure along with necessary context. Error codes can be categorised along two factors
  - Impact : Either temporary where a server re-deployment would solve the issue. Or permanent where an unexpected outage creates access halt to the application and erodes on customer trust
  - Actionable : Either user controlled where a session refresh or permission grants solve the obstructions. Or development team controlled where failure condition can only be resolved via a support ticket raised and technical team exploring deeper into the situation

Conventions that emerge as a consequence of building on the instrumentation process lead to the creation of standard attributes like resource IDs, naming conventions like resource main operation/resource sub operation and templates like signal severity level/cross service interaction trace.

## Cost management

Telemetry collected and stored in backend storage contributes to resource consumption and projects need to ensure resources are consumed within the available budget limits. For the purpose of instrumentation, the major bottleneck is telemetry processing. Decisions on where to drop the attributes assigned and collected in the telemetry would lead to efficient management of resource consumption. But the choice to drop attributes is expensive for the sake of observability. Two action plans are encouraged for the same:

- Redundant attribute collection : Events must always contain an exhaustive collection of attributes without having to bother on discarding context. Decision to discard can be taken after a time range expiration rather than prior
- Flexible scaling strategy : Event data when collected and stored at scale can be concentrated towards specific user base, region, resource depending on the application use case and user demands.

Having decided on telemetry processing, cost controls can be set in place for the backend storage and can be viewed along two perspectives

- Obvious cost : consists of storage, memory, compute, bill payments, labour. Quantitative measurements and assessments can allow team leads to make appropriate decisions.
- Hidden cost : confusions from data or disjointed backend storage causing delayed incident time detection. Time detection is a measurable metric such as MTTD, MTTR but this is often a singular metric that is a consequence of unmeasurable factors

To improve upon cost controls further, a technical focus that provides greater autonomy at the instrumentation stage is sampling and the sampling approach has to be taken seriously to ensure observability is not compromised. Sampling is either done before or after emission.

Sampling before emission can be approached in two possibilities : metric records or probability based head sampling of records. Metrics are an inherent sampling strategy of observability data due to the aggregation of attributes during the numeric computation. Probability based head sampling assumes a subset of samples be chosen out of the entire set with pure randomness and it is precisely because of the randomness that it poses huge risk to observability adoption during critical outages or long tail race conditions as the necessary telemetry samples during these situations will be unavailable.

Sampling after emission only has one possibility named probability based tail sampling. This collects the entire set of telemetry records and performs a check on all of the records before taking the decision to store or drop. The check can be based on any customized logic most suitable to the project, hence providing greater levels of trust and flexibility for developers following on the instrumentation practices.

## Structured events

An event is any data emitted from an application but for observability, it represents a record of everything that occurred during a unit of work. A structured event is a parsable event record consisting of key value pairs. Being able to describe the intricate details during a particular operation under the scope of a unit of work allows one to view the internal system state in various perspectives. Although the event data type was defined later as the fuel of telemetry, it also is capable of allowing developers to deduce the three pillar telemetry data samples from event records.

### Derivation of metrics

Metric consists of a numeric value representing the system state under a particular aggregation stored as a time series. When rendered in a dashboard, it provides simple visibility as a line chart into system performance at a rudimentary and component level. A metric event record consists of

- Timestamp : Moment of recording the metric
- Name : Describing the component and the performance measured
- Value : The number recorded
- Type : Category that the metric can be allotted into paving way for tags
- Associated attributes : Context that describes more about the component or system being measured

Legacy approaches to metric collection that still apply to infrastructure components in current software applications assume a pre-existing condition on which the value needs to be recorded, limiting the aggregation possibilities. Pre-aggregation for metric storage loses necessary information on the raw metric values prior to the aggregation. When the same metric is divided into its raw inputs and stored in a structured event, it provides greater flexibility in how the metric is being computed and aggregated. Factors like uneven sample sizes, anomaly samples, distribution skews can be considered with fairness.

### Derivation of logs

Logs consist of a textual description of the operation within a unit of work, providing information on the state, process, calls and data. These are typically stored in unstructured formats because they were intended to be easy for humans to read but makes it harder for machines to parse and filter precisely due to this reason. Textual data can only be parsed with regex engines working on every query run on large log blob files which increases log fetch and filter load.

Moving from unstructured logs to structured logs provides the first simple representation of a structured event though the scope of the record only consists of a single probably narrow unit of work. Data types written in json format with appropriate key-value pairs make it easier for machines to parse and filter. Rendering the log data becomes accurate and convenient for developers during incidents or bug resolution due to flexible choice of attributes within a timeframe, in the form of multi-perspective tables. Filtering logs can be further enhanced by storing a request ID for every operation and querying on the request ID for single incident isolation.

### Derivation of traces

Traces represent an interrelated series of events within a single request end-to-end linking the events with a unique hierarchy and sequence. Depending on the features and requests offered to the end users, the complexity of a trace can vary. It was initially created as a means to debug issues by pinpointing the exact location an error was raised or an anomaly was initiated. The nature of a trace data type created a primary responsibility of capturing system interdependencies describing traversal of process, machine and network boundaries.

A trace record consists of the following components :

- Trace ID : a unique ID describing the overall request commenced in the running application
- Span ID : a unique ID representing a given span where spans describe the operation within a unit of work similar to structured logs
- Parent span ID : a unique ID describing the parent from which the span was spawned, leading to the nesting relationship of operations within a request
- Timestamp : initial invocation of the user, vendor or service request call
- Duration : overall time it took for the request to complete or get interrupted on error

Traces can easily be derived from event data types with the essential trace ID, span ID and parent span ID. In particular the parent span ID, which is responsible for the nesting relationship, allows the construction of a DAG and a waterfall render of the trace sample for a given request. Traces do not have to be stored as a whole singular data type but instead be divided to the individual spans and stored efficiently as JSON records.

### System views

Given an exhaustive collection of attributes in an event record, various system views can be derived as per choice of dimension. Raw numeric values can be aggregated as per convenience to display a metric such as avg or p99 and the same metric can be divided to multiple visual panels as per contextual attributes like region or build or user ID, enabling slice and dice analysis. This encourages post decision approach of data shape and aggregation rather than pre decision approach.

System views can also be expanded to portray contextual description of the event by deriving logs or traces as per appropriate set of attributes. Tabular visuals for logs and waterfall visuals for traces.

## Wide events

Teams must strive to collect attributes that provide an event record consisting of high cardinality and high dimensionality. The list of attributes must always be as exhaustive as possible with reduction applied for the purpose of cost and storage management in later stages of the product maturity.

An exhaustive list of attributes that can be ideally collected for any type of application consist of the following

### Service and Code

#### Service attributes

Easy attributes to describe the service being owned, managed and developed. These help determine teams of responsibility for a given service and necessary tasks can be outsourced or delegated with a clear structure.

- service.name : name of the service
- service.environment : environment in which it is running
- service.team : team managing the development

![wide-events-service](./images/part-2/wide-events-service.png)

#### Infra attributes

Given a service, this covers all the resource related attributes explaining how the service performs. Resource consumption during runtime provides the necessary operative perspective rather than a static picture.

- instance.id : ID of the instance
- instance.cpu : amount of cores available
- instance.memory : amount of RAM available
- instance.type : type of instance as named by vendor

![wide-events-infra](./images/part-2/wide-events-infra.png)

#### Orchestration attributes

Depending on the application, this covers attributes describing architecture and setup within that architecture for the service. Focus shifts towards the platform monitoring for the essential application setup emerging from the pre-defined allocation and organization of server resources.

- container.id : ID of the Docker container
- container.name : name of the container used by runtime
- cluster.name : name of the K8 cluster service runs in
- pod.name : name of the K8 pod service runs in
- cloud.zone : availability zone of service run
- cloud.region : region of service run

![wide-events-orchestration](./images/part-2/wide-events-orchestration.png)

#### Build info attributes

This covers attributes capturing deployment procedures as followed by CICD workflows capable of displaying the sequential nature of deployment execution as well as track records for version cycles.

- service.version : version string of the build image
- service.build.id : ID assigned to build by the workflow
- service.build.commit : Git has of the deployed commit
- service.build.pr_url : URL of the PR responsible for deployment
- service.build.deployment.time : timestamp of deployment initiation
- service.build.deployment.owner : owner who approved the deployment
- service.build.deployment.trigger : reason of trigger for deployment
- service.build.deployment.duration : time taken for workflow completion

![wide-events-build-info](./images/part-2/wide-events-build-info.png)

#### Feature flags

Monitoring feature flag options in the application provided to end users in production in order to validate project and business objectives and capture performative indicators to validate the feature developed.

- feature_flag.feature_a : bool value of the feature flag provided to users

![wide-events-feature-flags](./images/part-2/wide-events-feature-flags.png)

#### Dependency versions

Monitoring dependencies used by the application and their pinned versions to ensure security and quality compliance as per organizational agreement but also maintain awareness of available and deprecated function calls provisioned by installed dependencies.

- library_a.version : version number of package used

### Request and execution flow

#### HTTP attributes

Capturing attributes related to API interactions via HTTP protocol to the extent where the API layer can be described like a contractual document which in turn shines light to discrepancies that do not follow accepted contracts or push data sizes in the API interactions to the edge.

- server.address : host name of HTTP server handling the request
- url.path : endpoint path succeeding base URL
- url.scheme : API protocol used for request interaction
- url.query : query provided in the endpoint request call
- http.request.id : ID of the request
- http.request.method : HTTP request method
- http.request.body_size : size of request payload
- http.request.header.content-type : value of specific request header
- http.response.status_code : HTTP status code returned
- http.response.body_size : size of the response body
- http.response.header.content-type : value of specific response header

![wide-events-http](./images/part-2/wide-events-http.png)

#### User agent attributes

Capturing additional attributes pertaining to client device and condition of operation during API interactions in order to obtain better visibility into client state.

- user_agent.original : value of the user-agent header
- user_agent.device : device type derived from the user-agent header
- user_agent.os : OS derived from the user-agent header
- user_agent.browser : browser derived from the user-agent header
- user_agent.browser_version : browser version derived from the user-agent header
- user_agent.service : custom user-agent header indicating app service name
- user_agent.service_version : custom user-agent header indicating app service version
- user_agent.app : OS of mobile app if request is obtained from there
- user_agent.app_version : version of mobile app if request is obtained from there

![wide-events-user-agent](./images/part-2/wide-events-user-agent.png)

#### Route attributes

- http.route : route pattern that endpoint is matched against
- http.route.param.id : extracted ID from the route pattern
- http.route.query.sort_dir : query parameters relevant to the response

#### Timing attributes

Recording duration of smaller operations within the request for calculating overarching measures like latency and throughput but also specific regressions and long tail consequences.

- auth.duration_ms : time taken for authentication
- payload_parse.duration_ms : time taken for payload parsing by schemas
- sub_operation_a.duration_ms : time taken for sub operation at particular layer or component

![wide-events-timing](./images/part-2/wide-events-timing.png)

#### Async request attributes

This covers component/layer breakdown of a request and is capable of providing richer detail on long tail requests by enabling a filtered focus on particular components leading to the long tail consequences.

- stats.http_requests_count : number of HTTP requests triggered during main request
- stats.http_requests_duration_ms : cumulative time of HTTP requests triggered
- stats.postgres_query_count : number of postgres queries triggered during main request
- stats.postgres_query_duration_ms : cumulative time of postgres queries
- stats.redis_query_count : number of redis queries triggered during main request
- stats.redis_query_duration_ms : cumulative time of redis queries
- stats.vendor_calls_count : number of calls to vendor’s API during main request
- stats.vendor_calls_duration_ms : cumulative time of vendor API calls

![wide-events-async-request](./images/part-2/wide-events-async-request.png)

#### Error attributes

Capturing details on issues and interruptions within a request and improving upon error handling user-flows with deeper analysis on the records providing any anomaly context.

- error : bool value for success or failure of request
- exception.message : exception log message
- exception.type : exception type
- exception.stacktrace : exception stack trace containing further code bug details
- exception.expected : bool value to distinguish business logic validated vs unexpected errors
- exception.slug : unique and greppable tag to identify code location of error

![wide-events-error](./images/part-2/wide-events-error.png)

### User and Business Context

#### User attributes

User attributes must be collected with the intention that a percentage of users contribute to the majority of the company revenue as per Pareto’s principle and attributes must be capable of describing these users as well as distinguishing them from the normal users.

- user.id : ID of the user
- user.type : type of user as per feature provisions under tiers
- user.auth_method : method used to authenticate into the application
- user.team.id : ID indicating aggregate collection of users in team
- user.org.id : ID indicating aggregate collection of users in org
- user.creation_timestamp : creation timestamp of the user account in the application
- user.assumed : tracking users that can be identified by internal methods
- user.assumed_by : PIC capable of identifying users by internal methods

![wide-events-user](./images/part-2/wide-events-user.png)

#### Rate limit attributes

Capturing in-built rate limits in the application in order to monitor the product configurations but also enable concentrated focus on anomaly user behaviours and user situations.

- ratelimit.limit : limit configured in the application
- ratelimit.remaining : limit budget remaining for the user
- ratelimit.used : limit budget used by the user
- ratelimit.reset_at : timestamp at which limit will be reset in future

#### Localization attributes

User properties that describe how they access and interact with the application shining light to potential code bugs.

- localization.language_dir : language that user accesses the application in
- localization.country : country from which user accesses the application
- localization.currency : currency used by user to perform payment

### Operational Context

#### Uptime attributes

Measuring the duration of service running when the user requests were handled. Storing these data points reveals unforeseen deployment failure cases not easily discoverable through code analysis.

- uptime_sec : number of seconds since service was started
- uptime_sec_log_10 : number of seconds since service was started in log scale

![wide-events-uptime](./images/part-2/wide-events-uptime.png)

#### Metrics

It must be noted that metric values collected here are incomplete since they can only be measured during traffic flow and must not be used for alerting but rather for quick analysis of services and application during debugging

- metrics.memory_mb : amount of memory used by service during request
- metrics.cpu_load : CPU load of the system during request
- metrics.gc_count : last observed number of garbage collection
- metrics.gc_pause_time_ms : time spent in garbage collection
- metrics.co_routines_count : number of asyncio coroutines running
- metrics.event_loop_latency_ms : cumulative time spent on waiting for next event loop

![wide-events-metrics](./images/part-2/wide-events-metrics.png)

### Filtering attribute

Entering a filtering attribute in specific telemetry records to clearly indicate that these records are wide events. This helps differentiate between crucial service and system instrumentation and surplus instrumentation records

- main : bool value to indicate wide crucial events

## Strategies for Instrumentation

Following OpenTelemetry SDKs and tools to set up and expand on instrumentation for the application, different strategies apply for different use cases within a project. Although wide and structured events are required to obtain observability, existing telemetry provided by OpenTelemetry under the three-pillar model can be used to the team’s advantage for the same objective of observability capabilities

### API Requests

For applications serving customers or other software callers, APIs are the prominent method used to establish communication between the two parties, following a client-server model. OpenTelemetry provides the collection of traces that does a satisfactory job in enabling observability for API requests. Traces need to be constructed and collected with appropriate context but also a clear objective of what it is supposed to explain during analysis. Spans within a trace can be defined by adhering to two characteristic questions:

- Interesting : does the unit of work under concern contribute to the overall request performance such as latency or failure?
- Aggregable : do the attributes in the span allow to display a trend in the application internals when grouped by them?

Answering the two questions above provides the following list of domains divided by clean boundaries for span creation:

- API request handler
- DB query
- Vendor calls
- Cache lookup
- Message queue publish
- Schemas for input and output validations
- Service layers for business logic

### Alternative architectures

Not all projects consist of dependencies and code logic stringed together to form APIs for customers. Certain projects also need to consider alternative architectures whose approach to observability vary as follows

#### Streaming services

Three types of use cases generally use streaming services which are

- ETL pipeline
- Event driven business
- Planet scale analytics

Streaming services contain various stages each of which processes different requests in different timestamps. Unlike an API request which is End-to-End with a clear duration interval, different stages in a streaming service can have different priorities. In order to obtain best visibility into the internals of the streaming service, traces must be displayed in a timeline progression with trace record hierarchy associated for each stage. This visibility is at the fleet level for the system analysis for the streaming service

![trace-waterfall-vs-pipeline-timeline](./images/part-2/trace-waterfall-vs-pipeline-timeline.png)

For specific incidents, pipeline performance is best assessed using base metrics like success and failure of pipeline jobs. OpenTelemetry enables the collection of metric exemplars, which allows a metric to be associated with a trace record that can then be used for appropriate slice and dice

#### Asynchronous processes

Usual workflows for asynchronous processes involve scatter-and-gather approach. For these workflows the scatter processes must cover all necessary attributes in the child span and the root span under the main request must collect all context from a summarization span roll up.

Another workflow for asynchronous processes consists of long duration stages which are allowed to run independently during the request execution. There are two approaches to instrumenting the workflow

- Divide the overall asynchronous process into various producer-consumer stages interacting with each other and at the long duration stage bottleneck, ensure consumer traces are collected appropriately for the overall duration
- Maintain an in-memory file that collects the appropriate attributes into a wide event record while emitting a heartbeat signal during the overall request as a metric or log ensuring the event record gets published only after the entire request is completed

![async-long-running-jobs](./images/part-2/async-long-running-jobs.png)

#### Serverless operations

These are stateless operations that do not rely on the team to manage the server orchestration for code deployments. Certain SDKs in OpenTelemetry are capable of consuming more resources in the server that would require stateful declarations. Instrumentation needs to follow its own workflow as per these steps

- Stateless SDK perform attribute setup and emission of raw events to a separate collection layer
- Collection layer consists of stateful SDK and OTel collector which processes individual raw events into a consolidated wide and rich event record
- Consolidated event record is forwarded to appropriate telemetry backend store

#### Extended Berkeley Packet filters

In applications requiring observability at the kernel level, eBPF allows the system to capture those deep details due to its ability to run as a program that is small, self-contained and safe. These programs do not corrupt memory or make the application process crash. They are dissociated with the process which makes them free of runtime overhead and control levers independent of process restart.

### Three pillar telemetry incorporation

OpenTelemetry provides the standard accepted across the industry for telemetry categorization into three pillars - metrics, logs, traces. For the purpose of observability, teams must be able to decide how to use each of the pillars to their advantage rather than rigidly choose a given pillar or collect the telemetry data following a given approach. Each pillar must be seen as an essential signal that contributes to layering, not duplicating. Layers are created based on the depth to which each signal enables observability for a component or unit of work in the system. Metrics provide a quick timeline investigation of software dependability indicators, logs provide the parameters influencing the unit of work, traces provide the end to end context for a client-server request or alternative architecture operations.

Certain standards that teams can adopt at initial stages are

- Operation boundaries : an ability to clearly define the service or component boundaries for a system operation provides the least conflict capability into observability since that makes it easy to narrow down on specifics during issues
- Consistency : establishing a naming convention for instrumentation attributes among the team reduces confusion, duplications and revisions. To make the convention easier to track, schemas can be version tracked in the code base undergoing appropriate refactoring as per application evolution
- Collection : records intended to be captured and stored in backend storage must be transported by appropriate pathways governed by the OpenTelemetry collector. Telemetry must conform to OpenTelemetry compatibility for collector to accept and transmit the records and also be sampled with right strategies for storage management
- Rigorous : records must adhere to strict procedures when capturing each attribute to ensure overall software dependability is not compromised. Capturing attentive details like units collected alongside original attributes, expanding the set of groupable keys for primed aggregation, redaction and masking for security conformity in sensitive data
