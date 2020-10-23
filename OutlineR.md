# Requirements Specification

## 1. Introduction

###    1.1. Purpose

#### 1.1.1. This document states the requirements of server-side hypertext file storage to enable a publicend user browsing system. These requirements serve as a basis for the acceptance procedure of this system. The document is also intended as a starting point for the design phase.


### 1.2. Scope

#### 1.2.1. The requirements in this document outline the required file permissions of all site pages, css files, script files, and media content located on a website. Additional protocols such as the web server/browser architecture and all Internet Stack Protocols are excluded from the scope, and are assumed to work according to IEEE standards. When this system is implemented properly, the hercules.cs.uregina.ca web server will be able to serve website files to end users.

### 1.3. Definitions, acronyms, abbreviations

#### 1.3.1. CSS: “...”

#### 1.3.2. Hercules: “...”

#### 1.3.3. HTML: “...”

#### 1.3.4. HTTP: “...”

#### 1.3.5. PHP: “...”

#### 1.3.6. public_html: “...”

#### 1.3.7. etc...

### 1.4. References

#### 1.4.1. https://www.cs.uregina.ca/Technical/department/yourhomepage/basics.html

#### 1.4.2. https://validator.w3.org/

#### 1.4.3. etc...

### 1.5. Overview

#### 1.5.1. Section 2 of this document gives a general overview of the system. Section 3 gives more specific requirements for functions offered. These functions are categorized according to the class of objects they support: directories, upload directories, css files, image files, php files, ... 2. Overall description

## 2. Overall description

### 2.1. Product perspective

#### 2.1.1. There are no interfaces to other systems. The hypertext pages will be internally consistent and
able to load all inline content. All public pages will be accessible by public internet end users. Product functions

### 2.2. Product functions

#### 2.2.1. The system provides 1 kind of function: proper file permissions to enable public website access. User characteristics

### 2.3. User characteristics

#### 2.3.1. Users of this system are web developers who may know how to code locally run HTML files but who may not have experience setting file permissions to be accessible by a web server.

### 2.4. Constraints

#### 2.4.1. Only files in the ​public_html​ folder will be served by the hercules web server.

### 2.5. Assumptions and dependencies

#### 2.5.1. It is within the ability of the web developer to write and validate valid xhtml code.

#### 2.5.2. The Internet protocol stack, HTML interpreter, and web server protocols are up-to-date, compatible, and following standard protocols.

### 2.6. Requirements subsets

## 3. Specific Requirements (by Objects)

### 3.1. CSS, HTML, media, and script files

#### 3.1.1. Permissions set to 644

### 3.2. Publicly accessible file storage directories

#### 3.2.1. Permissions set to 711 (including home directory, ‘~/’)

### 3.3. Publicly uploadable directories

#### 3.3.1. Permissions set to 777