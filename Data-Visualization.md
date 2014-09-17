Hive (querying) sits on the top of Hadoop
ETL tasks require automation
Case study: StubHub
Bridged the gap between data management and data visualization (dash boards) using DYnamic SQL.
However, due to the poor indexing of the data warehouse, latency was an issue. 
-Thereafter they came up with an idea to store the data, necessasry for rendering the dash board, on the network in the form of CSV files, just to mitigate the latency issue. 
And ofcourse, since the data stored on network is static, updating the static pages with latest information is done on daily basis.
Frontend:
-With the back end data ready for access, the ability to showcase it dynamically and interactively was the next step.
-D3.js, a JS library employing the concept of creation and modification of the DOM (documents) made entirely dependent on the data, was used to implement the front end.
-Finally stubhub was able to improve their BI module by making it more responsive and interactice thus delivering a data delivery model. 


  