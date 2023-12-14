PDR-Admin is built using Angular 16 and is currently deployed in AWS.

# Authentication
In order for a user to perform an authenticated request, the API service required the following:
* JWT from OIDC after IDIR authentication
* Api key

The user will be prompted to log in if they are not logged in, have an invalid token or has an expired token. By logging in, they will authenticate with OIDC to get a JWT that will later be used for authenticated requests

The API key is forwarded from AWS through the config service upon load of the application.

Both of these components are put into the header of requests which is then picked up by the authorizer in AWS. 

![pdr-admin-authentication drawio](https://github.com/bcgov/parks-data-register/assets/10578223/583977d6-1752-409c-9414-8790962df827)

# Components and services

## Base level components and services

Eagle engine is comprised of the code that is common across several other government projects such as Day Use Pass and Attendance and Revenue. At the moment, these components and services are manually maintained across projects.

NGDS toolkit is comprised of common components and services created and maintained by Digitalspace that are available via NPM. Ideally, all eagle engine components and services will moved to the NGDS toolkit.

![pdr-admin-components drawio](https://github.com/bcgov/parks-data-register/assets/10578223/4be30263-0630-49dd-8cff-23bf045cb7bf)

## Protected Area Module

Anything to do with protected areas is placed in a module. The structure of the protected areas module can be copied as a template for future record types.

![pdr-admin-protected-area-module drawio](https://github.com/bcgov/parks-data-register/assets/10578223/99665e81-b173-40a3-9dd3-5659d350b4d8)

## Site routing

![dr-admin-routing drawio](https://github.com/bcgov/parks-data-register/assets/10578223/02b199cf-23c8-41d9-b3e0-7edfe64129f4)

# Services
## Breadcrumb
TODO
## Data
TODO
## Autofetch
TODO