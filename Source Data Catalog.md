# Main CDM Database - `GROUSE_DEID_DB` or `GROUSE_DEID_DB`
## Schema - `CMS_PCORNET_CDM` 
Secure views of PCORnet CDM derived from **CMS RIF files**
|CDM View|Individual # (%)|Encounter #|Observation #|
|--------|----------------|-----------|-------------|
|V_DEID_ADDRESS_HISTORY||NA||
|V_DEID_DEATH||NA||
|V_DEID_DEMOGRAPHIC||NA||
|V_DEID_DIAGNOSIS||||
|V_DEID_DISPENSING||||
|V_DEID_ENCOUNTER||||
|V_DEID_ENROLLMENT||NA||
|V_DEID_PROCEDURES||||

## Schema - `PCORNET_CDM_<XX>`
Secure views of PCORnet CDM derived from **GPC sites' electronic medical records**. `<XX>` represents site's abbreviation (ALLINA, IHC, KUMC, MCRI, MCW, MU, UIOWA, UNMC, UTHOUSTON, UTHSCSA, UTSW, UU, WASHU) and the checkbox
|CDM View*|ALLINA|IHC|KUMC|MCRI|MCW|MU|UIOWA|UNMC|UTHOUSTON|UTHSCSA|UTSW|UU|WASHU|
|---------|------|---|----|----|---|--|-----|----|---------|-------|----|--|-----|
|V_DEID_CONDITION|C|C|C|C|C|C|C|C|C|C|C|C|C|
|V_DEID_DEATH|C|C|C|C|C|C|C|C|C|C|C|C|C|
|V_DEID_DEATH_CAUSE||||||||||||||
|V_DEID_DEMOGRAPHIC|C|C|C|C|C|C|C|C|C|C|C|C|C|
|V_DEID_DIAGNOSIS||||||||||||||
|V_DEID_DISPENSING||||||||||||||
|V_DEID_ENCOUNTER||||||||||||||
|V_DEID_ENROLLMENT||||||||||||||
|V_DEID_IMMUNIZATION||||||||||||||
|V_DEID_LAB_RESULT_CM||||||||||||||
|V_DEID_MED_ADMIN||||||||||||||
|V_DEID_OBS_CLIN||||||||||||||
|V_DEID_OBS_GEN||||||||||||||
|V_DEID_PCORNET_TRIAL||||||||||||||
|V_DEID_PRESCRIBING||||||||||||||
|V_DEID_PROCEDURES||||||||||||||
|V_DEID_PRO_CM||||||||||||||
|V_DEID_VITAL||||||||||||||

* C: consistently populated
* P: partially populated
* N: not populated/empty

# Auxciliary Databases
|Database|Schema|Object|Name|Description|
|--------|------|------|----|-----------|
|NPPES_NPI_REGISTRY|NPPES_FEB|BASE TABLE|NPIDATA|Main NPPES database|
|NPPES_NPI_REGISTRY|NPPES_FEB|BASE TABLE|NPI_ENDPOINTS||
|NPPES_NPI_REGISTRY|NPPES_FEB|BASE TABLE|NPI_OTHER_NAMES|Other names for NPI|
|NPPES_NPI_REGISTRY|NPPES_FEB|BASE TABLE|NPI_PRACTICE_LOCATION|More Detailed information on Practive Location|
|NPPES_NPI_REGISTRY|NPPES_FEB|BASE TABLE|NPI_TAXONOMY|NPPES Taxonomy Descriptions|
|ONTOLOGY|ACT_ONTOLOGY|BASE TABLE|*|All ACT ontology tables|
|ONTOLOGY|GROUPER_VALUESETS|BASE TABLE|*|Multiple valuesets extracted from public resources|
|ONTOLOGY|LOINC|BASE TABLE|*|LOINC data dictionary|
|ONTOLOGY|RXNORM|BASE TABLE|*|RXNORM data dictionary|
|ONTOLOGY|UMLS_STAGE|BASE TABLE|*|UMLS Metathesaurus|