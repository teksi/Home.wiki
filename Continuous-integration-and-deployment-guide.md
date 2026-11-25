# General

We aim to have as much as possible uniform Continuous integration / deployment (CI/CD) process between modules and code organisation.

## Modules

Every module has its own repository, which is provided from the template repository. 

Here is a list of the tools used for CI/CD.

## GitHub Actions

We use GitHub Actions to test and deploy new releases of TEKSI modules.

### Typical workflows :

* [Documentation builder](https://github.com/teksi/wastewater/blob/main/.github/workflows/docs-builder.yml) : Builds the documentation
* [Plugin package](https://github.com/teksi/wastewater/blob/main/.github/workflows/plugin-package.yml)
* [Datamodel builder](https://github.com/teksi/wastewater/blob/main/.github/workflows/datamodel-dumps-documentation.yml)

## Precommit

Precommit is deployed on every repository as a github app. It requires a `.pre-commit-config.yaml` at the root of the repository. It checks for linting and good python formating.

A bandit security check is run against the code to enhance the code security. 
Example for TEKSI wastewater :
https://github.com/teksi/wastewater/commit/0608da0ebd911f4d21a1281e930cd220a78d5f50


## Dependabot

We use dependabot as dependency checker bot. Pull requests are opened every quarter automatically. The CI checks if it can be updated without introducing breaking changes.

### Pull requests
GitHub actions are running on every pull request to :
* Assess no regression occurred on current unit tests
* Provide useful artefacts for testing purposes

### Releases
When a new release is set, GitHub actions are providing dumps and necessary assets to ease the deployment of any TEKSI module.

### Documentation
Any merged pull request on the documentation will provided an updated version of the online documentation.

### Translation
Scheduled and triggered GitHub actions are updating the translations strings.

### Updating Ubuntu version
Based on the release map the Ubuntu version is,adapted

Sample: see https://github.com/teksi/wastewater/pull/989/changes

