# General

We want TEKSI modules to be technically as similar and simple as possible to avoid extra maintenance and high development costs. This Guide is meant to list mandatory elements to deal with release management of TEKSI modules.

## ⚙️ Release management process
We strongly rely on GitHub actions to ease the CI/CD process and provide to end users the most recent and quality builds for our modules.

## 🙋 People
We are currently searching for release managers for each module. These people should be in charge of following the general roadmap and organize and collect feedback from testing sessions.

**If you are interested, please let us know at info(at)teksi.ch**

Current people involved in release management:
* @ponceta

## Creating a pre-release or a release

Creating a pre-release or a release is pretty simple, with adequate GitHub rights, every release manager will be able :

1. To select a Tag (ex. 2026.0.1 for a release, 2026.0.1rc7 for the 7th pre-release of the 2026.0.1 version)
2. To select the previous tag (previous latest release (not pre-release)
3. Generate release notes
4. Label release as Pre-release or Latest (production ready)
5. Optionally create a discussion to gather all comments on a specific release.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/6891d918-0eb6-4950-b1cf-2b71a62fdb75" />

Creating a release is very simple, 

## Releases and CI/CD

Any module used in production should have a tagged version (Release) which is identified by a release number. Numbering should be set in a similar way for all modules. As a matter of code quality assessment, a continuous integration (CI) process should conduct proper testing before getting into a continuous deployment (CD) process.

# Roadmap
Every **Major** Release is based on the Long Term Release (LTR) of any software used (QGIS, PostgreSQL, postgis, ...)

Every **Minor** Releases are built to ensure the new functionalities integration (from modules and used softwares mentionned here above)

[Check the detailed Roadmap](https://github.com/teksi/Home/wiki/TEKSI-modules-releases-and-roadmap) for the release currently supported!

