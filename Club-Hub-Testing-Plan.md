_Change Log_

| **Version** | **Change Date** | **By** | **Description** |
| --- | --- | --- | --- |
| version number | Date of Change | Name of person who made changes | Description of the changes made |
| 1   | 27/02/2024 | Eyal Zingerman | Initial draft |
|     |     |     |     |

# **Introduction**

The goal of ClubHub is to be a platform for University of Manitoba students to create, join, and participate in student clubs. This document describes the testing process for ClubHub.

## **Scope**

### In-Scope

There are currently 2 features that are being are being tested. The first is the ability to register an account, login to an account, and be able to use the site as guest. This feature also includes the ability to be considered an administrator of a club once you have created it. The second feature is to have a page for each club, displaying club information and events, and the ability for the club administrators to add events.

### Out-of-Scope

There are 3 features that are not being tested. The features are concurrency validation, finding clubs based off interests, and having a home feed. Concurrency validation is making sure that only one admin per club can make changes at a time, and that changes do not bring errors to users in real time. Finding clubs based off interests is the functionality of a user being recommended clubs based on their input interests. Having a home feed will consist of posts and events of clubs that are you are part off, or other recommended clubs.

## **Roles and Responsibilities**

Our team did not have specific roles that restricted them to specific tasks. Every team member is classified as a Full-Stack Developer, as everyone was involved in every part of the process, UI, Backend, database, and DevOps.

| **Name** | **Net ID** | **GitHub username** | **Role** |
| --- | --- | --- | --- |
| Simon Wermie | Wermies | swermie1 | Full-Stack Developer |
| Meshvi Patel | Patelmp2 | meshvii | Full-Stack Developer |
| Om Sevak | Sevako | Om-sevak | Full-Stack Developer |
| Eyal Zingerman | Zingerme | Eyal-Zin | Full-Stack Developer |
| Itay Nudel | nudeli | nudeli | Full-Stack Developer |

# **Test Methodology**

## **Test Levels**

Our project currently has unit test for the backend, and manual UI testing. Testing will expand as development continues.

## **Test Completeness**

We will consider our tests complete when we get 100% test coverage, and all tests are executed and pass, and if all open bugs are fixed or will be fixed in the next sprint.

# **Resource & Environment Needs**

## **Testing Tools**

- GitHub actions
- Mongo Supertest
- Jest

## **Test Environment**

Hardware requirements:

- A computer with a stable internet connection
- A computer cable of running a basic local development

Software requirements:

- Windows 8 and above