Welcome to the LMD-dhis2 wiki!

## Running DHIS2 and OpenFn locally
- Running OpenFn locally: https://docs.openfn.org/documentation/devtools/home
- DHIS2 Docker instance: https://developers.dhis2.org/docs/#starting-a-local-dhis2-instance

### Steps
- Run docker locally
- Access local site at http://localhost:8080/dhis-web-commons/security/login.action


### Adding new org units
- Run this OpenFn job against server: https://github.com/dsurrao/LMD-dhis2/blob/main/openfn/save-orgunits-to-dhis2/expression.js
- In DHIS2, add user permissions for data entry for above org units

## Jobs on OpenFn.org
### Dominic's project
#### MSR Fetch from DHIS2
Fetches CHA monthly service reports from DHIS2. Runs daily at 8AM UTC. This triggers the job `MSR Save to MySQL`.
#### MSR Save to MySQL
Saves data fetched from `MSR Fetch from DHIS2` to LMH MySQL database.
#### Fetch org units from lastmile_ncha
Fetches organization units from MySQL database. Run manually. This triggers the job `Save org units to DHIS2`. These two jobs together are used to bulk load organization units into the DHIS2 instance.
#### Save org units to DHIS2
Creates organization units in DHIS2 with data fetched using `Fetch org units from lastmile_ncha`.

