# **MongoDB Basics** <br>
 MongoDB is, in a barebones explanation, a cloud-based cluster server site. Upon signing up for an account, you can choose to pay for a subscription (relatively cheap ones at that) or sign up for free. Our team explored the free option. <br>

 The free option is the title "Shared", which allows you to create a public cluster that needs to be hosted on a running computer. Here is a brief description from the MongoDB site about the usage of shared clusters. <br>

## MongoDB Shared Cluster Description <br>
"Use Shared clusters as economical clusters for getting started with MongoDB and for low-throughput applications. These clusters deploy to a shared environment with access to a subset of Atlas features." <br>

As told, the shared clusters are meant for sites and backends that do not acquire high amounts of internet traffic or bandwidth. Since this project only requires 10 users to be accessible to the server at a time, the Shared cluster will be suitable for the needs of this project. However, further portions of this research will detail the "Dedicated" and "Serverless" portions of MongoDB should a switch be required. <br>

## Getting Started<br>
### Choice of Language <br>
MongoDB allows you to choose between dozens of different programming languages at the start in order to determine what language the user is most comfortable with. Further examples and code snippets are provided as a starting basis by MongoDB in order to help introduce the concepts of database deployment<br>

### The Cloud Server <br>
MongoDB has 3 different options for hosting your database: AWS, Google Cloud, and Azure. All are viable options, each with its own dedicated server locations. The best course of action for any team is to choose the provider with the most local dedicated server for ease of access to the information. <br>

### Cluster Tiers<br>

After choosing your Cloud Provider, MongoDB has 3 options for the Shared Cluster tier: MO, M2, M5. M0 is the only free option, offering 512MB of storage, while M2 provides 2GB and M5 provides 5GB. <br>

### Security QuickStart<br>
After the initial setup of your cluster, MongoDB now asks to set up permissions to access the database. You can choose to access by either username/password combination or by a certificate. You are also prompted to use an IP address to determine login credentials, but MongoDB will automatically fill in that information by clicking the "Use my current IP address" button.<br>

##After Setup <br>
After setting up your cluster, it is quite simple to keep tabs on all of your data. On top of that, you can immediatly connect existing projects from MongoDB Shell, VSCode, or using MongoDB built-in GUI's. Past that, Mongo seems to keep track of almost everything for you: how many accesses there are, the types of data being fed, API calls, etc.

## MongoDB Dedicated Cluster Description <br>
There are listed two different kinds of Dedicated Clusters; one for high-traffic applications, and one for low-traffic applications. <br>

### High-Traffic Applications Description <br>

"M30+ cluster tiers support production environments with high-traffic applications and large datasets. These clusters support replica set and sharded cluster deployments with full access to Atlas features. Some clusters have variants, denoted by the ❯ character. When you select these clusters, Atlas lists the variants and tags each cluster to distinguish their key characteristics."<br> 

### Low-Traffic Applications Description <br>

"M10 and M20 cluster tiers support development environments and low-traffic applications. These clusters support replica set deployments only, but otherwise provide full access to Atlas features. These clusters run on burstable performance infrastructure." <br>

## MongoDB Serverless Cluster Description <br>

Serverless just means the application is hosted on AWS servers. Here is a quick description of it. <br>
"For applications hosted on [AWS] that require low-latency and high-throughput I/O, Atlas offers storage options using locally attached ephemeral NVMe SSDs. The following cluster tiers have an NVMe option, with the size fixed at the cluster tier." <br>