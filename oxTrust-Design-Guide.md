# oxTrust API Design Documentation 

## 1 - Objective of the API 

   In it's initial version, the API was supposed to enable access to the features
available via the existing oxTrust UI to the outside world by providing what was mostly 
a one-to-one mapping of the existing . The aim of current and future versions of the API 
is to serve as a true middleware between oxAuth and the API consumer. This is achieved by 
providing a fine or finer grained set of endpoints via the API , therefore not tying 
the evolution of the API to the evolution of the oxTrust UI. The API should not be too fine 
grained though , to avoid the risk of having oxAuth too tightly coupled to oxTrust. 

## 2 - Authentication 

   We will continue using UMA2 to provide API protection. That said, UMA API protection routines will be moved 
from the oxTrust API where they currently reside into the API code itself , which will then be a standalone 
java web application.


## 3 - Response status handling 

  It is important that API consumers get the right status to indicate success or failure, especially 
in the case of failures. 

### 3.1  - HTTP Status Codes 
 
The following HTTP Status Codes will be used.

#### 3.1.1  - HTTP Success codes 

|HTTP Status Code| HTTP Status Message | API Usage |
|----------------|---------------------|-----------|
| 200            | OK                  | Used when fetching (HTTP GET) or updating (HTTP PUT) a resource is successful|
| 201            | Created             | Used when creation of a resource is successful (HTTP POST) |
| 204            | No Content          | Used when a resource is updated (HTTP PUT). Optionally , Use HTTP 200 OK|

#### 3.1.2 - HTTP Error codes 


|HTTP Status Code | HTTP Status Message | API Usage |
|-----------------|---------------------|-----------|
| 400             | Bad Request         | Used when the request to the server contains malformed data|
| 404             | Not Found           | Used when fetching a single resource yields no result or deleting a non-existing resource |
| 500             | Internal Error      | Used when a server side error occurs when processing the request|


## 4 - HTTP verbs usage  

 The following table details the http verbs allowed to be used and in what context they can be used in the API. 

|HTTP Verb | API Usage |
|----------|-------|
| GET      | Used when fetching a single instance of a resource or a list of resources |
| POST     | Used when creating a new resource |
| PUT      | Used when updating an existing resource   | 
| DELETE   | Used when deleting an existing resource   |


## 5 - Testing and testing tools selection

 Every feature must be unit , functional and performance tested. 
Three categories of tests will be need to be written:
  
  1. Unit tests using JUnit 
  2. Rest service functionality testing using [Karate](https://github.com/intuit/karate)
  3. Rest service performance testing using [Karate](https://github.com/intuit/karate)


## 6 - Audit Logging 
   Every API call must be logged , especially non-idempotent API calls. 
Audit logging should be done in such a way as to allow their easy search and retrieval 
for inspection. Also abstractions should be put in place to allow different 
kinds of logging facilities to be used.


## 7 - API Documentation 

   We will rely on the OpenAPI 3.0 specification for documentation. Operations should be 
properly documented , but even more importantly , models (resources) must be properly 
documented.

## 8 - Resource Objects 

  Domain models , i.e. conceptual object models of a domain's behaviour and structure (entities,
  data , relationships) , as found right now in oxCore , need to be separated from resource models
  which are exposed to API consumers via the API. Instead of directly exposing domain models , we 
  need to expose usecases.  

## 9 - REST API Design Constraints 

   As the API cannot be designed at will, we need to establish some rules/constraints that guide 
how it's elements are to be designed and implemented. Inspiration for this came mostly through 
Roy Fielding's books and papers.

### 9.1 - URIs Constraints

 We will first introduce a couple of REST based terminology that will be used in this section. 

#### 9.1.1 Document Resource
   
   A document resource is akin to an object instance or a database record. It's state representation
typically includes both fields with values and links to other related resources (HATEOAS). A document 
may have child resources that represent it's specific subordinate concepts 

#### 9.1.2 Collection Resource 

   A collection resource is a server-managed directory of resources. API consumers can have resources added to 
  it. However, it's up to the collection to choose to create a new resource or not.

### 9.1.3 Store Resource 

   A store resource is a client-managed resource repository (by client here , we mean the API consumers).
A store resource lets an API consumer put resources in, get them back out , and decide when to delete them.

### 9.1.4 Controller Resource 

   A controller resource models a procedural concept. Controllers are like executable functions, with parameters
   and return values.
  
1. Forward slash separators (`/`) must be used to indicate a hierarchical relationship 
1. A trailing forward slash (`/`) should not be included in URIs 
1. Hyphens should be used to improve URI readability 
1. Underscores should not be used in URIs 
1. Lowercases should be preferred in URI paths.
1. File extensions should not be included in URI paths.  

### 9.2 - Data Type Constraints 

## Build Architecture Constraints 



