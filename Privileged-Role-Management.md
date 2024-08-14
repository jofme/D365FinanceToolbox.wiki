**Feature: Privileged Role Management**  
**Initial Release: July 24**  
**Feature Name: Finance Toolbox: Privileged Role Management**  
**Package: Finance Toolbox**  
**Experimental: No**

## Privileged Role Management

### Overview

The **Privileged Role Management** (PRM) feature offers advanced request-based security role assignment capabilities targeted entities that want to achieve SOX compliance.  
PRM comes with a complete trail of all requests, approval steps and assignments. This trail can be exported using data entities, and be used for IT auditing. 

It uses standard security roles; All it does is that it adds or removes roles from a user.

_**Notice:** Organization assignment is not yet supported_

This feature can use D365 F&O workflows to manage and control security roles within D365, and with approvals tailored to the entity needs.

  ![image](https://github.com/user-attachments/assets/f55582da-7d10-4b95-88af-5ae2fcb4da2f)




The feature can be used in several fashions:
- Support staff assigning roles to users or groups, with one or more mandatory references.
- Documentation of approval process for role assignment.
- Consultants or auditors needs certain roles for a set amount of time.
- External supporters needs to request roles for themselves.
- Time-boxed self-service role assignments.

***

### Security Roles
- **Finance Toolbox: Invoke privileged role management processing service**  
  Role that enables execution of PRM processing batch job.
- **Finance Toolbox: Privileged role management administrator**  
  Configuration of parameters related to PRM.
- **Finance Toolbox: Privileged role management request manager**  
  Configuration of available roles, ability to see all roles, and delegate approvals.

***

### Parameters
`System administration / Setup / Privileged role management / Privileged role management parameters`  
![image](https://github.com/user-attachments/assets/d7cd8c16-ee41-4b21-925d-bade6ffd3b3d)

- **Require approval:** Enables workflows. If not set, all requests will be automatically approved.
- **Maximum length of assignment:** Maximum time a role can be assigned for.
- **Allow overlapping requests:** Enables users to create requests for roles that have an existing open request.

**Number Sequences**
- **Eligibility Id:** ID of roles configured for PRM.
- **Request Id:** ID of role requests.
- **Assignment Id:** ID of role assignment records.

### Roles Available for Requests

Available roles (Eligible roles) are configured on the "Assign users to roles" form.  
![image](https://github.com/user-attachments/assets/4b8e26bf-61f5-4d8c-a1a8-f6fe32edd0a9)

Roles can be configured for:
- **Directly on user** (Table)
- **On user group** (Group)
- **All** (All)

Start dates and end dates control when a role can be requested.  
Max duration controls how many hours a role can be requested for.

### Request Creation

Role requests can be made in two ways:
- **Common:** Create request for own user (Self-service role request)  
  `Common / Privileged role management / Role requests`  
  ![image](https://github.com/user-attachments/assets/f55582da-7d10-4b95-88af-5ae2fcb4da2f)
- **System Administration:** Create requests for all users (Service desk role request)  
  `System administration / Inquiries / Privileged role management / All role requests`  
  ![image](https://github.com/user-attachments/assets/acfedc13-46ee-48ad-920b-be23673d1bc3)  

A created request will automatically get its earliest possible start date/time based on open requests for the user.  
New approved requests will automatically end overlapping requests with the end date/time set to infinite.

A role request has the following stages:
- **Created:** A request has been created but not yet submitted for workflow.
- **Submitted:** Request has been submitted for approval using the workflow engine.
- **For approval:** A workflow has started for the request.
- **Approved:** The request has been approved and is ready for role creation.
- **Assigned:** A role has been created for the request.
- **Expired:** The role assignment has expired.
- **Rejected:** The role was rejected during workflow approval.

You start the creation process by clicking on "Create role request."  
![image](https://github.com/user-attachments/assets/42df21ac-6458-4151-a0ae-7c618c80535b)

An assigned role can always be ended immediately by clicking on the "End assignment" button.  
![image](https://github.com/user-attachments/assets/880e36bd-7cbb-4c93-8cd2-dc89c7412030)

### Workflow

The workflow for PRM is called "User role request" and can be found using the following path:  
`System administration / Workflow / User workflows`

The workflow types have the following actions available:
- **Approval:** Normal workflow approval.
- **Automated task:** Approve request.
- **Automated task:** Deny request.

![image](https://github.com/user-attachments/assets/cc29e0db-21d7-4747-8ee0-41a0a9f3f6e6)

A list of requests assigned to the current user for approval can be found here:  
`Common / Privileged role management / Role requests assigned to me`  
![image](https://github.com/user-attachments/assets/1b3599d8-fb66-4647-8ad6-159b1756b1de)

### Processor Batch Job

The following batch job must be enabled for automatic assignment and expiration of roles:  
`System administration / Periodic / Privileged role management / Privileged role management processing`  
![image](https://github.com/user-attachments/assets/e9e90427-6af2-4e33-b156-b8376df1b29d)
