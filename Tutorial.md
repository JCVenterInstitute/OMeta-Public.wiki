## Introduction

This tutorial gives a quick introduction to OMeta application about how to setup a project using [CLI](CLI). 

**Project Name:** MIxS Demo Project  
**Event Names:** ProjectRegistration, ProjectUpdate, SampleRegistration, SampleUpdate, Sequencing Assay

## Setup Project and Project Metadata

[ProjectSetup.csv](#) file will be used to setup MIxS Demo Project and its metadata. 
 
First column **Project** describes that section is to create a new project. Second row has project setup attributes and the next row has related data. 

| Project  | | | |
| --- | --- | --- | --- |
| ProjectName  | ParentProjectName | ProjectLevel | Public |
| MIxS Demo Project  |  |  | 1 | 1 |

Section starting with **ProjectMetaAttributes** is to setup project meta attributes. Second row has required attribute names for project metadata setup.

| ProjectMetaAttributes  | | | | | | | |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ProjectName | Label | DataType | Required | AttributeName | Desc | Options | Order |
| MIxS Demo Project |  | float | F | Submit to INSDC |  |  | 1 |

Section starting with **EventMetaAttributes** is to setup event meta attributes. Second row has required attribute names for event metadata setup.

| EventMetaAttributes  | | | | | | | | | |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ProjectName | EventName | SampleRequired | Label | DataType | Required | AttributeName | Desc | Options | Order |
| MIxS Demo Project | ProjectRegistration | F |  | float | F | Submit to INSDC |  |  | 1 |

> .../ometa/cli/load_multiple.sh ProjectSetup.csv

## Setup Sample and Event Metadata

[SampleSequencingAssaySetup.csv(#) file will be used to setup sample and event metadata for MIxS Demo Project. 

Section starting with **SampleMetaAttributes** is to setup sample meta attributes. Second row has required attribute names for sample metadata setup.

| SampleMetaAttributes  | | | | | | | |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ProjectName | Label | DataType | Required | AttributeName | Desc | Options | Order |
| MIxS Demo Project |  | string | F | Lat Lon |  |  | 1 |

Section starting with **EventMetaAttributes** is to setup event meta attributes. Second row has required attribute names for event metadata setup.

| EventMetaAttributes  | | | | | | | | | |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ProjectName | EventName | SampleRequired | Label | DataType | Required | AttributeName | Desc | Options | Order |
| MIxS Demo Project | SampleRegistration | T |  | string | F | Lat Lon |  |  | 1 |
| MIxS Demo Project | Sequencing Assay | T |  | string | F | Seq Meth |  |  | 1 |

> .../ometa/cli/load_multiple.sh SampleSequencingAssaySetup.csv

## Load Project and Event Data