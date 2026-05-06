# Deployment of Databricks Using Github

## Permanent Branches

### `dev` 
Contains code that has been developer unit tested, meaning the module(s)

### `qa`
* Code deemed tested and complete, therefore ready for production.
* The __only__ branch the QA workspace may be connected to.

### `prod`
* Production ready code
* The __only__ branch  the production workspace may be connected to.


Developers create new work & bug fixes in feature branches based on `dev` branch
