A factor hampering transdisciplinarity is the different terminology within SSH and STEM. Therefore the Wiki page Glossary was set up. On this page you will find information on a variety of terminology used both in Social Sciences and Technical Development - you will also find information on which terms not to use. Please read thoroughly, the page will be updated continuously.

<details>
<summary>Chatbot</summary>
<p>A computer program designed to simulate conversation with human users, especially over the internet.
It can be integrated with messaging application like Whatsapp, Facebook messenger, Telegram. These are called OUTPUT CHANNELS</p>
</details>
<details>
<summary>Co-Creation</summary>
<p>definition of Co-Creation</p>
</details>
<details>
<summary>Dashboard</summary>
<p>A data dashboard is an information management tool that visually tracks, analyzes and displays key performance indicators</p>
</details>
<details>
<summary>Data lake</summary>
<p>definition of data lake</p>
</details>
<details>
<summary>Integration</summary>
<p>definition of integration</p>
</details>
<details>
<summary>Migration</summary>
<p>definition of migration</p>
</details>
<details>
<summary>Product</summary>
<p>definition of product</p>
</details>
<details>
<summary>Prototype</summary>
<p>definition of prototype</p>
</details>
<details>
<summary>ETL</summary>
<p>ETL (Extract, Transform, Load) describes the process of loading data from one or more source system(s) and storing them in a destination system. The destination system represents the data in a different way than the source system(s), e.g. aggregated, transposed, integrated, etc.</p>
<p>The ETL-process is usually executed at set time intervals (batch). However, depending on the source and destination systems, it is possible to implement a streaming approach.</p>
<h3>Extract</h3>
<p>The ETL process begins with extracting data from a source system. To keep the load on the source system minimal, the data is loaded as-is and copied and stored in the same structure as the source. The data can be loaded from many sources, can be structured or unstructured and it's quality may vary. Data is usually not transformed or augmented in any way, although it is possible to store some metadata about the extraction process (such as a timestamp of the last successful load).</p>
There are roughly 3 approaches in extracting the data from a source system:
* Full Load: each run, all data is copied over. This is the most simple way and least prone to errors, but is also the most resource intensive. Depending of the data volume and storage system of the source, this approach may or may not be feasible.
* Change Data Capture: each run, only new or changed records are loaded. This greatly reduces the data that needs to be copied over each run, but adds complexity to the extraction process. The source system also needs to support this, either by having a "change or insert timestamp" on each record or by using a storage system that provides this functionality (e.g. some RDBMS).
* Streaming: with this approach, instead of running the extraction at set time intervals, the changes are sent to the destination system as they happen in the source. This has the advantage thath the load is spread out over time instead of having a "spike" at a certain time. But, again, this adds complexity and the source system needs to support this (e.g. by supporting a message queue).
Source technologies may include:
* Relational databases
* Webservices (SOAP, REST, ...)
* Message queues (Kafka, RabbitMQ, ...)
* File systems (FTP, HDFS, S3, ...) containing flatfiles (CSV, ...) or binary storage formats (ORC, Parquet, ...)
<p>As noted, this stage greatly depends on the capabilities of and technologies used by the source system. As such, the extraction system needs to be flexible enough to be able to cope with these heterogenous source technologies and data formats.</p>
<h3>Transform</h3>
<p>In this stage, a set of rules and functions are applied to the source data to convert it to another structure for the destination system to consume. These functions include the following:</p>
* Select which data is loaded into the destination system, by selecting only certain columns or filtering the records 
* Validating, correcting, flagging or removing incorrect or incomplete data (data cleansing)
* Joining data from multiple source systems
* Translating values, e.g. from code values to descriptions or aligning codes from multiple systems
* Calculation values
* Aggregating data
* Transposing data
<h3>Load</h3>
The transformed data is loaded into the target system. Depending on the needs of the destination system, the data can either be replaced or added to the destination to keep historic data. Metadata is added to be able to audit the loading process, identify the version of the data, etc. The data structure must adhere to the schema of the destination storage system.
</details>