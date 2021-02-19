## SDK Design

The SDK is designed in a modular fashion to layer in a rich set of features for building FHIR native mobile solutions. The repository is split into two libraries: Core SDK, Data Capture with a current proposal to create a new library for CQL.

The initial set of features has been developed in consultation with a consortium of development partners. The current set of features being developed include:

+ Data Access API (FHIR resource management using FHIR protos)
+ Storage API (via Sqlite DB)
+ Sync API (sync capabilities to a FHIR server)
+ Search API
+ Data Capture API (Structured Data Capture library)
+ CQL Engine API (Planning to separate into CQL Library using https://github.com/DBCG/cql_engine)
+ Smart Guidelines API (future support: see https://www.who.int/news/item/18-02-2021-from-paper-to-digital-pathway-who-launches-first-smart-guidelines) 

## Roadmap
The current plan is for alpha release of the Core SDK
