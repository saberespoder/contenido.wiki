Contenido publishing system is built on top of three main pillars: 

- **[Contentful](https://www.contentful.com)** as articles (and any related entities such as categories, authors, questions and answers) management platform. Super flexible for data manipulation and easy to use for publishers.

- **Middleman static sites generator [setup](https://github.com/saberespoder/contenido)** which trained to interact with Contentful and upload resulting pages into S3 bucket associated with [Contenido domain](http://contenido.saberespoder.com/)

- **Circle** or any other CI