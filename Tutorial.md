## Introduction

This tutorial gives a quick introduction to OMeta application about how to setup a project using [CLI](CLI). 

**Project Name:** MIxS Demo Project  
**Event Names:** ProjectRegistration, ProjectUpdate, SampleRegistration, SampleUpdate, Sequencing Assay

## Setup Project and Metadata

[ProjectSetup.csv](#) file will be used to setup MIxS Demo Project and its metadata. 
 
First column **Project** describes that section is to create a new project. Second row has project setup attributes and the next row has related data. 

| Project  | | | |
| --- | --- | --- | --- |
| ProjectName  | ParentProjectName | ProjectLevel | Public |
| MIxS Demo Project  |  |  | 1 | 1 |

Second section starting with **ProjectMetaAttributes** is to setup project meta attributes. Second row has required attribute names for project metadata setup.

| ProjectMetaAttributes  | | | | | | | |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ProjectName | Label | DataType | Required | AttributeName | Desc | Options | Order |
| MIxS Demo Project |  | float | F | Submit to INSDC |  |  | 1 |

Second section starting with **EventMetaAttributes** is to setup event meta attributes. Second row has required attribute names for event metadata setup.


| EventMetaAttributes  | | | | | | | | | |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ProjectName | EventName | SampleRequired | Label | DataType | Required | AttributeName | Desc | Options | Order |
| MIxS Demo Project | ProjectRegistration | F |  | float | F | Submit to INSDC |  |  | 1 |
