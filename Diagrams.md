Placeholder for example diagrams and other ideas...  


```plantuml
@startuml

!define WEB_SERVERS node
!define APP_SERVERS node
!define LOAD_BALANCER node
!define DATABASE_CLUSTER node
!define CACHING_LAYER node
!define READ_REPLICAS node
!define CDN node
!define DATABASE_BACKUPS node

!define AWS_BORDER_COLOR #2D8CFF
!define APP_BORDER_COLOR #FF7E00
!define DB_BORDER_COLOR #00C957

!define AWS_BORDER_COLOR_LIGHT #99BFFF
!define APP_BORDER_COLOR_LIGHT #FFC08A
!define DB_BORDER_COLOR_LIGHT #A2F0A5

!define CDNRADIUS 100

!define LOAD_BALANCER_COLOR #CCCCCC
!define CDN_COLOR #CCCCCC

!define DATABASE_CLUSTER_COLOR #B2D8B2
!define READ_REPLICAS_COLOR #99CC99
!define CACHING_LAYER_COLOR #FFD1A6

!define AWSTAGCOLOR darkcyan
!define APPTAGCOLOR darkorange
!define DBTAGCOLOR darkgreen

!includeurl https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/v14.0/dist/AWSCommon.puml
!includeurl https://raw.githubusercontent.com/awslabs/aws-icons-for-plantuml/v14.0/dist/AWSNetworking.puml

!define ELLIPSIS ...

!define DYNAMIC_STACK
!includeurl https://raw.githubusercontent.com/bschwarz/puml-themes/master/themes/foundation.puml
!theme foundation

title High Availability Web Application with Database

skinparam note {
  BackgroundColor White
  BorderColor Black
}

!define DATABASE_AZ "[#2D8CFF]AZ[#000000]"
!define DB_STORAGE "#8A2BE2"
!define PRIMARY_DB "[#000000][#2D8CFF]Primary DB[#000000]"
!define SECONDARY_DB "[#000000][#2D8CFF]Secondary DB[#000000]"
!define STORAGE_CLUSTER "#00C957"
!define NETWORK_BORDER_COLOR #000000

!define CDNRADIUS 100

actor User

User -down-> LoadBalancer : HTTP Requests

LOAD_BALANCER LOAD_BALANCER_COLOR {
  User -down-> LoadBalancer : HTTP Requests
}

WEB_SERVERS(app=WEB_BORDER_COLOR, bordercolor="#00C957") {
  User <--> LoadBalancer : HTTP Requests

  @AWSTAGCOLOR
  Web Servers

  User -down-> WebServers : HTTP Requests
  WebServers -up-> User : HTTP Responses
}

APP_SERVERS(app=APP_BORDER_COLOR, bordercolor="#00C957") {
  @APPTAGCOLOR
  Application Servers
}

DATABASE_CLUSTER(cluster=DB_BORDER_COLOR, color=DB_BORDER_COLOR_LIGHT) {
  @DBTAGCOLOR
  Database Cluster
  WebServers -up-> ApplicationServers : Application Logic
  ApplicationServers -down-> DatabaseCluster : Queries
  ApplicationServers -down-> ReadReplicas : Read Queries

  DATABASE_AZ storage_type=STORAGE_CLUSTER {
    @DBTAGCOLOR
    Primary Database
  }
  DATABASE_AZ storage_type=STORAGE_CLUSTER ELLIPSIS
  @DBTAGCOLOR
  Secondary Databases

  DATABASE_BACKUPS DATABASE_AZ {
    @DBTAGCOLOR
    Database Backups
  }

  DATABASE_AZ Database -down-> ReadReplicas : Replication

  ReadReplicas read_replica="READ_REPLICAS_COLOR" {
    @DBTAGCOLOR
    Read Replicas
  }

  DATABASE_AZ <--> CachingLayer : Cache Queries
}

CACHING_LAYER(cluster=CACHING_LAYER_COLOR) {
  @DBTAGCOLOR
  Caching Layer
  ApplicationServers -down-> CachingLayer : Cache Queries
}

CDN(cluster=CDN_COLOR) {
  @DBTAGCOLOR
  Content Delivery Network
  WebServers -down-> CDN : Serve Static Content
  CDN -down-> User : Cached Content
}

DATABASE_CLUSTER <--> DATABASE_BACKUPS : Regular Backups

@enduml
```