> # Pipeline Tests

You can find here the complete documentation of the pipeline tests :
- [Postman](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Deployment:-Pipeline-Tests#postman)
- [Safetel Workspace](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Deployment:-Pipeline-Tests#safetel-workspace)
- [Postman Utils](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Deployment:-Pipeline-Tests#postman-utils)
- [Scenario](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Deployment:-Pipeline-Tests#scenario)
- [Scenario Staging](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Deployment:-Pipeline-Tests#postman-utils)

---
> ## Postman

You can find the Postman workspace using the software Postman:
- Safetel

Only three persons are allow to access it:
- Maxence Abela
- Guillaume LeBerre
- Arthur Boulliard

---
> ## Safetel Workspace


The workspace is organised the following way:
- Backend
- Postman Utils
- Scenario
- Scenario-Staging

> Backend

The backend folder is organised the following way:
- Account
- Authentication
- Box
- Embedded
- Engine
- Internal Dev

---
> ## Account


These tests are dedicated to test the endpoint:
- ``/account/``

Inside every folder tests, You can find two folders :
- **Success**
- **Error**

The success folder test the only test the success request of the endpoint.
The error folder test the maximum error cases.

---
> ## Authentication


These tests are dedicated to test the endpoint:
- ``/authentication/``

Inside every folder tests, You can find two folders :
- **Success**
- **Error**

The success folder test the only test the success request of the endpoint.
The error folder test the maximum error cases.


---
> ## Box

These tests are dedicated to test the endpoint:
- ``/box/``

Inside every folder tests, You can find two folders :
- **Success**
- **Error**

The success folder test the only test the success request of the endpoint.
The error folder test the maximum error cases.

---
> ## Embedded

These tests are dedicated to test the endpoint:
- ``/embedded/``

Inside every folder tests, You can find two folders :
- **Success**
- **Error**

The success folder test the only test the success request of the endpoint.
The error folder test the maximum error cases.

---
> ## Engine 

These tests are dedicated to test the endpoint:
- ``/engine/``

Inside every folder tests, You can find two folders :
- **Success**
- **Error**

The success folder test the only test the success request of the endpoint.
The error folder test the maximum error cases.

---
> ## Internal Dev

These tests are dedicated to test every route you are currently working on, before organizing them.


> Postman Utils 

The Postman Utils folder is organised the following way:
- All Collections 
- Single Collection
- All Environments
- Single Environment

Theses requests can be used to perform basic operations on Postman, in order to retrieve specific datas.


> Scenario

The Scenario folder is organised the following way:
- **Account Lists**
- **Account Infos**

The scenarios are lists of tests perform in an organised order.
They attempt to test specific user path.

They can be easily launched by clicking on the folder, and then toggle the 'run' button

---
> ## Account Lists

This scenario is dedicated to test the user path:
- Account list, with blacklist, whitelist, history

---
> ## Account Infos 

This scenario is dedicated to test the user path:
- Account infos, with info, password, email

> Scenario-Staging

The Scenario-Staging folder is organised the following way:
- **Box**
- **Embedded**

The scenarios are lists of tests perform in an organised order.
They attempt to test specific user path.

The staged scenarios are the ones waiting to be added to scenarios.

---
> ## Box

This scenario is dedicated to test the user path:
- Box, with claim box, update, etc...

---
> ## Embedded

This scenario is dedicated to test the user path:
- **Embedded, with reverse evaluation, etc...**


> Test workflow

The pipeline works by calling the tests inside Scenarios automatically.







