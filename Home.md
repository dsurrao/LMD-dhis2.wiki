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
