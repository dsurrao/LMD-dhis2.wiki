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

## Database updates
This [script](https://github.com/dsurrao/LMD-dhis2/blob/main/openfn/db/de_cha_monthly_service_report_modifcations.sql) added new columns to the `de_cha_monthly_service_report` table.

The MSR header fields saved in these columns are: CHA ID, CHSS ID, District, Facility, Report Month, Report Year

QA can be performed to ensure that these pairs of columns have the same values:
- `cha_id`, `dhis_header_cha_id`
- `chss_id`, `dhis_header_chss_id`
- `district`, `dhis_header_district`
- `health_facility`, `dhis_health_facility`
- `month_reported`, `dhis_month_reported`
- `year_reported`, `dhis_year_reported`

The other columns are:
- `meta_last_edit_user`: the most recent DHIS2 user who edited that MSR
- `valid`: form data is valid if at least one field is not empty
- `meta_update_date_time`: auto-generated datetime value

## To do: Migrating to a production DHIS2 instance
Research needs to be done to see if DHIS2 metadata from the demo server instance can be exported and then imported into the target production server. 

This is essential to preserve metadata identifiers for data elements referenced in the scripts, e.g., in the [msr-save-to-mysql](https://github.com/dsurrao/LMD-dhis2/blob/main/openfn/msr-save-to-mysql/expression.js) script, this is a sample of data element codes used internally by the DHIS2 server:
- `1_2_a_routine_household_visits`: `Aix5nQuHZZ7`
- `1_2_b_births_community_home`: `zCnimxEoDLw` 
- `1_2_c_births_facility`: `m0hhusfnr83`


