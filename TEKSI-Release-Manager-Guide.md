# General

We want TEKSI modules to be technically as similar and simple as possible to avoid extra maintenance and high development costs. This Guide is meant to list mandatory elements to deal with release management of TEKSI modules.

## 🗓️Roadmap

[Check the Roadmap](https://github.com/teksi/Home/wiki/TEKSI-modules-releases-and-roadmap) for the release currently supported! This Roadmap is maintained by the Technical Group.

## 🗓️Communication

* General information: Once a year, we send all members general information about the publication of the major release in German and French (and possibly Italian).
* Technical information: We send information about the technical aspects of the release (including the testing calendar) in English to members of the technical and provider group, including providers from major cities.

**If you are part of a TEKSI member organisation and interested to be added to one of these mailing lists, please let us know at info(at)teksi.ch**

## ⚙️ Release management process
We strongly rely on GitHub actions to ease the CI/CD process and provide to end users the most recent and quality builds for our modules.

## 🙋 People
We have currently two **release managers** for all modules. These people are in charge of following the general roadmap and organize and collect feedback from testing sessions.

Current people involved in release management:
* @varrieta
* @mnappez

Supported by
* @sjib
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

# Roadmap Principles

Every **Major** Release is based on the Long Term Release (LTR) of any software used ([QGIS](https://qgis.org/resources/roadmap/), [PostgreSQL](https://www.postgresql.org/developer/roadmap/), [postgis](https://postgis.net/development/versions_eol/), ...)

Every **Minor** Releases are built to ensure the new functionalities integration (from modules and used softwares mentionned here above)

Releases and development of TEKSI modules follow a timebased schedule ([roadmap](https://github.com/teksi/Home/wiki/TEKSI-modules-releases-and-roadmap)).

    YYYY.0 versoins are Tech Preview.
  
    YYYY.1 versions are major release versions.

    YYYY.2 are minor release versions.

A new release will happen every four months. 

* In the first three months, **new development** is taking place. 
In the last month before a release, a **feature freeze** is invoked and the final month is used for testing, bugfixing, translation and release preparations. 
* After the release a call for packaging is issued.

Every Major release (starting 2025.0) is a long-term-release (LTR) that is maintained until the next long-term-release occurs.

<img width="1094" alt="release map steps" src="https://github.com/user-attachments/assets/7058a579-5a1c-43d7-a195-7967fe2a7218" />

## Development phase

In the development phase, developers work on adding new features for the next release. Early adopters can use the pre-releases or check out a pull request to see the development progress, do preliminary testing and provide bug reports and their thoughts to help with development.

## Feature freeze

In the feature freeze phase, new features are not allowed in anymore and the focus of everyone moves from enhancing TEKSI to stabilizing it. In this time all selected pull request have to be integrated into the prereleases for each module.

Users are invited to start **extensive testing of these prereleases** in their environment to verify that there are no issues, they wouldn’t want to see in the upcoming release. All such issues should be reported (see [Bugs, Features and Issues]). Everything that goes unnoticed, will also end up in the next release. Only in case of serious problems backports to a latest release will occur. Therefore testing of the prereleases and reporting issues is very important.

In the feature freeze, developers monitor the bugtracker and start working on fixing the reported issues and update the visual changelog with the features they added.

With the start of the feature freeze, the translation files will be updated so that translators can start their work. Note that this might be an incremental process as although the features are frozen, bug fixes might still introduce translation string changes.

Two weeks before the release, a **hard freeze** is initiated after which only fixes to severe problems and regressions introduced after the feature freeze are allowed in.

The release manager announces this on feature freeze.

## Release

On major and minor release dates, the release branch is created and the release is tagged and tar balls are prepared. _(to define for TEKSI: tar balls?)_

_(not necessary for TEKSI: The packagers are notified that packaging can begin.)_

Once the final releases are available the release can be [announced](https://www.teksi.ch/teksi-assainissment-pgee-version-majeur-2026-0-1/) and the website is updated accordingly.

## Release schedule

The schedule is aligned to produce roughly the same dates for each year given our four monthly releases with LTRs entering the LTR repo in late february.

Beginning after 2026.0 the development phase is always 12 weeks and the freeze phase is at least 5 weeks. Remainders are used to extend the freeze phase of LTR releases.

In the first four months after its release, a new LTR is also the current LR. In this phase, the new LTR doesn’t replace the previous LTR in the LTR repositories. This happens as soon as a new LR is released.

## Schedule 2026.0 Major Release

| Phase             | Date        | Comment              |
|-------------------|------------ |----------------------|
| Development Phase | 01.01.2026  |                      |
| Feature Freeze    | 11.06.2026  | delayed              |
| Hard Freeze       | 28.06.2026  | delayed              |
| Publishing        | 11.07.2026  | delayed from 31.3.26 |

## Schedule 2026.1 Minor Release

| Phase             | Date        | Comment              |
|-------------------|------------ |----------------------|
| Development Phase | 01.05.2026  |                      |
| Feature Freeze    | 31.07.2026  |                      |
| Hard Freeze       | 14.08.2026  |                      |
| Publishing        | 31.08.2026  | qwat delayed to 30.09.26 |

For detailed schedule and progress see https://github.com/orgs/teksi/projects/7/views/1

## Schedule 2027.0 Tech Preview Release

| Phase             | Date        | Comment              |
|-------------------|------------ |----------------------|
| Development Phase | 01.09.2026  |                      |
| Feature Freeze    | 30.10.2026  |                      |
| Hard Freeze       | 12.11.2026  |                      |
| Publishing        | 30.11.2026  |                      |

For detailed schedule and progress see https://github.com/orgs/teksi/projects/7/views/2

_TO DO: This schedule is also available as [“iCalendar”](https://teksi.ch/schedule.ics).

### Creation of Release schedule

1. Go to 
2. Create a new line: E.g. **TEKSI Wastewater Release 2026.1 Phase** (TEKSI Module Release and Release Number & Phase - Master issue for Release management) and choose 'Create new issue'

<img width="1920"  alt="grafik" src="https://github.com/user-attachments/assets/3ee60685-79d4-491b-9b84-45602f3632fe" />

3. Select the Repository you want the issue to be added - in this case TEKSI Wastewater

<img width="1920"  alt="grafik" src="https://github.com/user-attachments/assets/c9748d93-0cba-4d72-83e3-a2d8f9203032" />

4. Choose a Blank issue
<img width="600"  alt="grafik" src="https://github.com/user-attachments/assets/31f6bfb8-c020-4653-9a76-9c1df15dd346" />

5. Add label, type and select the respective Milestone (if it does not exist yet, please add one first)
<img width="600"  alt="grafik" src="https://github.com/user-attachments/assets/99fd433f-6915-4a25-98b9-cadf7b799483" />

<img width="600"  alt="grafik" src="https://github.com/user-attachments/assets/01debe50-1925-47cc-a9f4-c8b3dbdc06e7" />

<img width="600"  alt="grafik" src="https://github.com/user-attachments/assets/e6293a61-4c16-4b78-b4ba-dd3ad68c811f" />

6. Click 'Create"

You now have a new entry in your time line.

7. Click on the newly created issue:

<img width="1920" alt="grafik" src="https://github.com/user-attachments/assets/3e021d0c-b536-4075-92da-0dca1df5d810" />

8. Choose the + sign to add from / to dates

<img width="1500" alt="grafik" src="https://github.com/user-attachments/assets/30fa4eba-4125-4f3b-ad71-80d29a4b7fe8" />


9. Add four sub-issues with the same labels. Also add from / to dates

* Development Phase
* Feature Freeze 
* Hard Freeze
* Publishing

<img width="1920"  alt="grafik" src="https://github.com/user-attachments/assets/a309bb7b-2665-4caa-9b94-859400bb7476" />

You can use "[Release 2026.0](https://github.com/teksi/wastewater/issues/1019)" as template to see all details and how issues are linked. Later maybe a template for release issues could be created (similar to bugs etc.)

Do this for every module that you plan a release.


