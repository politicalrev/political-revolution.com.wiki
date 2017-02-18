This page introduces some of the technologies used in this project.

## WordPress Installation

* [Bedrock](https://roots.io/bedrock/) - The website is built from the Bedrock WordPress boilerplate as a starting point.
* [Composer](https://getcomposer.org/) - Bedrock includes Composer for mananging PHP dependencies.

## Front-End Tools

* [Sage](https://roots.io/sage/) - The theme is based on Sage. The theme files are in the directory: [web/app/themes/thepoliticalsage](https://github.com/politicalrev/political-revolution.com/tree/master/web/app/themes/thepoliticalsage).
* [Forty by HTML5 Up](https://html5up.net/forty) - The website's responsive design is based on this template.
* [Sass](http://sass-lang.com/) - Sage includes Sass for creating CSS stylesheets. Sass is an extension of CSS that adds features like variables, imports, and hierarchical (nested) selectors.
* [npm](https://www.npmjs.com/) - Sage includes npm for managing front-end dependencies.

## Version control

* **Git** - A distributed version control system. Distributed means there is no "central" repository, except by convention. When you clone a repo to your laptop, that clone is a complete mirror of the entire repository. Version control is the system that manages changes to the files- tracking history and adding changes (via branches and commits). Read the [Pro Git book](https://git-scm.com/book/) for a great overview.
* **GitHub** - A website that hosts git repositories. GitHub provides pull request code reviews and other workflow tools.

## Deployment

* [Docker](https://www.docker.com/) - Docker is a container platform. It allows us to deploy the same container locally or to production. When the code runs inside the Docker container, it will see the exact same environment. [In our case](https://github.com/politicalrev/political-revolution.com/blob/master/docker-compose.yml): Linux, PHP7, MySQL, etc.
* [Travis CI](https://travis-ci.org/) - Automated test and deploy. When your pull request is merged, Travis CI will automatically build and deploy the code.