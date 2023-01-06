The extract, load and transform (ELT) process can be summarised in the diagram below:

![workflow](res/img/elt-workflow.png)

# Extract and Load 
- A: [load source] The source SDAs files were first uploaded to a designated, encrypted S3 bucket via secured upload (TLS/SSL) 
- B: [configure development environment] Properly configure the chosen developer environment (e.g., local laptop, AWS cloud9 IDE, EC2 instance) to be accessible to source S3 bucket and S3 Secret Manager
- C: [install dependencies] Run `bash ./dep/setup.py` to install all required dependency libraries specified in the `./dep/requirement.txt` file
- D: [create config file] Open `./src/config.json` and fill out or modify required configuration information needed for running all the staging and transformation scripts
- E: [decrypt and decompress] Run `./src/stage/decrypt.py` in the configured developer environment  
- F: [extract and load] Run `./src/stage/stage_cms_care.py` in the configured developer environment  

# Transformation to PCORnet CDM
To improve interoperatability, we have implemented a process of transforming source Medicare RIF schema into PCORnet Common Data Model schema. Current transformation process is specific to Snowflake database. However, it can be easily adopted to PostGresql or MangoDB database backend (which supports stored procedure in javascript) but will require some adaptation to equivalent function objects in other types of databases. The following data lineage diagram demystifies how transformation is implemented associating the `.sql` scripts with source, intermediate, and target tables. The following list of entity relation diagrams (ERD) provides full data lineage details from source CMS RIF files to target CDM table (i.e., c2p transform).

- [ERD - c2p transform - enrollment](res/img/c2p_transform_enrollment.png)
- [ERD - c2p transform - demographic](res/img/c2p_transform_demographic.png)
- [ERD - c2p transform - death](res/img/c2p_transform_death.png)
- [ERD - c2p transform - lds_address_history](res/img/c2p_transform_lds_address_history.png)
- [ERD - c2p transform - encounter](res/img/c2p_transform_encounter.png)
- [ERD - c2p transform - diagnosis](res/img/c2p_transform_diagnosis.png)
- [ERD - c2p transform - procedures](res/img/c2p_transform_procedures.png)
- [ERD - c2p transform - dispensing](res/img/c2p_transform_dispensing.png)
- [ERD - c2p transform - obs_comm](res/img/c2p_transform_obs_comm.png)
- [ERD - c2p transform - payer_plan_period](res/img/c2p_transform_payer_plan_period.png)
- [ERD - c2p transform - cost](res/img/c2p_transform_cost.png)

G: Run parts of the `c2p/transform_step.py` on the configured developer environment. You may want to start with running the transformation step by step to identify and fix any bugs should there be any. The script consist of three parts: 
1) create table shells by running the DDL (data definition lanugaue) scripts in `./src/ddl`; 
2) load reference concept mapping tables pre-loaded in `./ref/` folder; 
3) run stored procedures in `./src/stored_procedures` for staging and transformation; 
3) stage source CMS tables in the staging area in a 1-to-1 fashion (i.e. 1 source table to 1 target table), including applying all the mapping tables and creating de-duplication indices (`./src/dml`); 
4) perform the final transformation step and write to target CDM table (`./src/dml`).  

For fully automated transformation, you can run `c2p/transform_full.py` on the configured developer environment without commenting out any steps, which runs all the steps mentioned above without requiring any human intervention. However, we would recommend running the stepwise transformation at least once to validate the underlying sql scripts.     