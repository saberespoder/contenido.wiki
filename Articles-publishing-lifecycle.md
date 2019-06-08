Contenido publishing system is built on top of three main pillars: 

- **[Contentful](https://www.contentful.com)** as articles (and any related entities such as categories, authors, questions and answers) management platform. Super flexible for data manipulation and easy to use for publishers.

- **Middleman static sites generator [setup](https://github.com/saberespoder/contenido)** which trained to interact with Contentful and upload resulting pages into S3 bucket associated with [Contenido domain](http://contenido.saberespoder.com/)

- **[Travis](https://travis-ci.org/saberespoder/contenido)** or any other CI

Typical article publishing lifecycle would look like this:

- One of Contentful features is custom webhooks so every time when Article save/publish event is triggered we also hit Travis CI endpoint to make at rebuild the latest commit from *master* branch of Contenido repo

- Along with other steps (see corresponding [instructions](https://github.com/saberespoder/contenido/blob/master/.travis.yml)) Travis CI downloads changed entries from Contentful

- Once entries downloaded into temporary CI directory – Middleman performs its main task and generates a bunch of static files using downloaded data as a database

- On the last step changed files are being transferred into S3 bucket

Thus it is not necessary to publish articles every time when something is being changed in the site representation (structure, layout, assets) – every time when new commit is merged with *master* branch CI build will regenerate and synchronize the whole site using files changed.