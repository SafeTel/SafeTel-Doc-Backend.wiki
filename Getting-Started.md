> # Getting Started with SafeTel-Back

This repository doesn't hold any code, it's only here for the Wiki section.

In this page you can find documentation about:
- [Requirements](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Getting-Started#requirements)
- [Launching Magi](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Getting-Started#launching-magi)
- [Documentation](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Getting-Started#reaching-dev--prod)
- [Reaching DEV & PROD](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Getting-Started#reaching-dev--prod)
- [Magi's Tools](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Getting-Started#magis-tools)
- [DevOps](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Getting-Started#devops)
- [External Services](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Getting-Started#external-services)

---
> ## Requirements

This guide is only made for Linux environements.

Magi is running by using Python3 and Docker.

Install:
- [python3](https://www.python.org/downloads/source/)
- [Docker](https://docs.docker.com/engine/install/centos/)

---
> ## Launching Magi

Magi is completely wrapped with Docker, so you have to launch it using it and Magi is made for it.

At the launch there is a lot of securities checking that you are allowed to launch it.

> Build Magi
```sh
$ sudo docker-compose build
```

> Launch Magi
```sh
$ sudo docker-compose up
```

> If you're encounting any weird reaction, just reset everything
```sh
$ sudo docker system prune -a
```

---
> ## Documentation

Magi is higly documented, here is a review of all the documentation made for it.

SafeTel Backend team is still here to answer to any of your questions.

> Official Documentation

[You can find the official documentation here.](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki)

This documentation is higly exhaustive, this is the reference in case of any doubt.

Each Endpoint has their Models of response, their rules, and their requirements.

Make sure to read everything.

> Swagger

There is an exhaustive Swagger for SafeTel devs at ``/swagger`` endpoint.

To get the URI base of DEV & PROD, please read the next section.

> Archives

[You can find the Archives repository here.](https://github.com/SafeTel/SafeTel-Doc-Backend-Archives)

Magi's documentation holds her own repository of archives for all the documenation.

This repository have records of Magi's documentation including:
- Official Documenation
- Swagger
- Insomnia reports

> Insomnia Reports

For developpement purposes we are using Insomnia.

[Install Insomnia following this link.](https://insomnia.rest/download)

This is a basic API request manager.

All the given Insomnia reports holds filled requests.

Make sure to be on the environement you want to reach.

> Postman

**The Postman is only here for the SafeTel Backend team.**

The Postman contains unit tests and is used for CI.

It contains scripts, and successfull, failure tests.

[Install Postman following this link.](https://www.postman.com/downloads/)

Reach SafeTel Dev Lead to get into the Postman.

> Code Documentation

[You can find an architecture documenation here.](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Magi)

If you are looking for a very specific documentation on the code.

Magi's code is highly commented, letting you know the most specific operations made.

If you have any doubt about a part of Magi's code contact SafeTel Back team.

---
> ## Reaching DEV & PROD

**DEV & PROD are kept secret for now.**

Contact SafeTel Back team to get the URI base of DEV or PROD.

---
> ## Magi's Tools

Magi have several internal tools, they must only be used on DEV server.

Every tools of Magi can be found at ``./tools/`` path of Magi's repository.

[You can find Magi's tools documentation here.](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Resume%3A-Tools)

> Amane

This tool cleans our DB every 24 hours.

You shouldn't touch this tools, contact SafeTel Back team before using it.

[You can find Amane's documentation here.](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Amane)

> Rei

This tool is made to copy DEV or PROD DB.

You shouldn't touch this tools, contact SafeTel Back team before using it.

> WILLE

This is made to create users in DEV DB quickly.

[You can find WILLE's documentation here.](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Wille)

---
> ## DevOps

Magi's is under CI & CD.

[You can find Magi's CI & CD documentation here.](https://github.com/SafeTel/SafeTel-Doc-Backend/wiki/Resume%3A-Deployment)


---
> ## External Services

Magi has external services for developpement purposes.

Contact SafeTel Back team to get the access to these tools.

This services won't be listed here for security matter.

