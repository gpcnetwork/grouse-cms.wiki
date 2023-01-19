# Welcome to the GROUSE wiki! 

Please review the main [README](https://github.com/gpcnetwork/grouse-cms#readme) page for all the following essential information about GROUSE: 
- [GROUSE Protocol and Compliance](https://github.com/gpcnetwork/grouse-cms#gpc-reusable-observable-study-environment-grouse)
- [GROUSE Data Source and Provenance](https://github.com/gpcnetwork/grouse-cms#data-resources) 

The figure below illustrates system architecture of the GROUSE environment, which is composed of a data lake, a data warehouse and analytic workbenches. 

(please refresh page if the figure is not immediately showing)

![grouse-architecture](res/img/grouse-architecture.png)

- A) `Data Lake`: data (including GDIT physical media) are loaded into secure S3 buckets via Secure Shell File Transfer Protocol (SFTP) or Transport Layer Security (TLS) 1.2 Protocol. 
- B) `Data Warehouse`: data is extracted and loaded into Snowflake for data transformation into the PCORnet Common Data Model and de-identification. 
- C) `Analytic Workbench`: to minimize the burden on researchers of learning to navigate the cloud environment, we adopted an AWS solution —service workbench, where approved users can self-service to deploy either Windows or Linux analytic “workspaces” of multiple analytical applications (e.g., R, Python, SAS) and varying computing power based upon their needs. From each analytical “workspace”, a dedicated connection can be created to the backend GROUSE database where researchers have full visibility to multiple schemas and can choose to either query from the original CMS schema or a transformed CDM schema. 

**************************************************************************************

## Key Stakeholders
- Principal Investigator: [Dr. Lemuel R. Waitman](mailto:lrwq3w@umsystem.edu) (DUA Custodian)
- Research Lead: [Dr. Xing Song](xsm7f@umsystem.edu) (Lead Faculty, Point of Contact)
- Technical Lead: Shaun Ferguson (Lead DevOps)
- Security Lead: Ernest Anye (Senior InfoSec)

## GROUSE Roles and Responsibilities
We design three primary roles following the key separation factor of "accessibility to raw CMS data":
- Role A (Data Provider): Project Staff designated in Role A generates finder file sending to GDIT and EMR datasets sending to MU, who will not be granted with access to CMS data.
- Role B (Administrator): Project Staff designated in Role B will function as GROUSE database administrator with full access to raw CMS data and user accounts, upon completion of extensive trainings.
- Role C (Analyst): Project Staff designated in Role C will be granted with access to part of CMS data or its limited and de-identified version in accordance with CMS DUA, upon completion of necessary trainings.

## User Manuals
We have put together a set of reference and training material organized into the following wiki pages:  
- [Snowflake Database User Manual](https://github.com/gpcnetwork/grouse-cms/wiki/Snowflake-Database-User-Manual)
- [AWS Service Workbench User Manual](https://github.com/gpcnetwork/grouse-cms/wiki/AWS-Service-Workbench-User-Manual)
- [GROUSE Access Request Process](https://github.com/gpcnetwork/grouse-cms/wiki/GROUSE-Access-Request-Process)

## Technical Documents
We will continue to publish technical documents to demystify the data provenance and lineage (e.g., extract, load, transformation, linkage and deidentification processes) to better serve the research purposes: 
- [Technical Documents on Data Transformation](https://github.com/gpcnetwork/grouse-cms/wiki/Transform-CMS-RIF-files-into-PCORnet-CDM)
- [Technical Documents on Data Linkage and Deidentification](https://github.com/gpcnetwork/grouse-cms/wiki/Linkage-and-Deidentification)

## Frequent Q&A
- [Source Data Catalog](https://github.com/gpcnetwork/grouse-cms/wiki/Source-Data-Catalog): -You may only be given access to a subset of the listed data schemas approved (DROC) for the use of the study following "minimally necessary dataset" principle-
- [Other Frequent Q&A](https://github.com/gpcnetwork/grouse-cms/wiki/Frequent-Q&A)



