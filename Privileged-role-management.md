**Feature: Privileged role management**\
**Initial release: July 24**\
**Feature name: Finance Toolbox: Privileged role management**\
**Package: Finance Toolbox**\
**Experimental: No**

### Overview
## Privileged Role Management

### Overview
The **Privileged Role Management** (PRM) feature offers advanced security role management capabilities designed to enhance the security and compliance of D365 F&O. This tool leverages request-based workflows to manage and control security roles within D365.

### Key Functionalities
- **Self-Service Role Request**
- **Request-Based Role Assignment**
- **Workflow Approvals**
- **Configurable Available Security Roles**
- **Workflow-based role Checks**
- **Just-in-time and timebound assignment of roles**
- **Least-privileged access to D365 F&O**
- **Audit and Compliance - Register of ITSM process directly on role assignment**


### Security roles
**Finance Toolbox: Invoke privileged role management processing service**\
Role that enables execution of PRM processing batchjob\
**Finance Toolbox: Privileged role management administrator**\
Configuration of parameters related to PRM\
**Finance Toolbox: Privileged role management request manager**\
Configuration of available roles, ability to see all roles and delegate approvals

In addition to this, and extension to the System User role has been made. This gives the user rights to approve workflows assigned to the user\
and create requests for the user itself.

New roles can be defined for your organization, such as a restrictive role only for requests for service desk users.

### Parameters
`System administration / Setup / Privileged role management / Privileged role management parameters`\
![image](https://github.com/user-attachments/assets/d7cd8c16-ee41-4b21-925d-bade6ffd3b3d)
* **Require approval:** Enables workflows. If not set, alle requests will be automatically approved
* **Maximum length of assignment:** Maximum time a role can be assigned for
* **Allow overlapping requests:** Enables uses to create requests for roles that has an existing open request

**Number sequences**
* **Eligibility Id:** ID of roles configured for PRM
* **Request Id:** ID of role requests
* **Assignment Id** IF of role assignment records

### Roles available for requests
Available roles (Eligible roles) are configured on the "Assign users to roles" form
![image](https://github.com/user-attachments/assets/4b8e26bf-61f5-4d8c-a1a8-f6fe32edd0a9)

Role can be configured for:
* **Directly on user** (Table)
* **On user group** (Group)
* **All** (All)

Start date and end dates controls the dates for when a role can be requested\
Max duration controls how many hours a role can be requested for

### Request creation

Role requests can be made in two ways:
* **Common:** Create request for own user (Self service role request)\
`Common / Privileged role management / Role requests`
![image](https://github.com/user-attachments/assets/f55582da-7d10-4b95-88af-5ae2fcb4da2f)
* **System Administration:** Create requests for all users (Service desk role request)\
`System administration / Inquiries / Privileged role management / All role requests`
![image](https://github.com/user-attachments/assets/acfedc13-46ee-48ad-920b-be23673d1bc3)
![image](https://github.com/user-attachments/assets/15c34833-78b2-4b37-8660-1182a64372d5)

A created request will automatically get's it's earliest possible start date/time based on open requests for the user\
New approved requests will automatically end overlapping requests with end date/time set to infinite.

A role request have the following stages:
* **Created:** A request has been created, but not yet submitted for workflow
* **Submitted:** Request has been submitted for approval using the workflow engine
* **For approval:** A workflow has started for the request
* **Approved:** The request has been approved, and are ready for role creation
* **Assigned:** A role has been created for the request
* **Expired:** The role assignment has expired
* **Rejected:** The role was rejected during workflow approval

You start the creation process by clicking on "Create role request"\
![image](https://github.com/user-attachments/assets/42df21ac-6458-4151-a0ae-7c618c80535b)

An assigned role can always be ended immediately by clicking on the "End assignment" button
![image](https://github.com/user-attachments/assets/880e36bd-7cbb-4c93-8cd2-dc89c7412030)

### Workflow

The workflow for PRM is called "User role request" and can be found using the following path:\
`System administration / Workflow / User workflows`

The workflow types has the following actions available
* **Approval:** Normal workflow approval
* **Automated task:** Approve role
* **Automated task:** Deny request

![image](https://github.com/user-attachments/assets/cc29e0db-21d7-4747-8ee0-41a0a9f3f6e6)

A list of requests assigned to the current user for approval can be found here:\
`Common / Privileged role management / Role requests assigned to me`
![image](https://github.com/user-attachments/assets/1b3599d8-fb66-4647-8ad6-159b1756b1de)


### Processor batch job

The following batch job must be enabled for automatic assignment and expiration of roles:\
`System administration / Periodic / Privileged role management / Privileged role management processing `\
![image](https://github.com/user-attachments/assets/e9e90427-6af2-4e33-b156-b8376df1b29d)


