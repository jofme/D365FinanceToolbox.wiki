**Feature: Privileged role management**\
**Initial release: July 24**\
**Feature name: Finance Toolbox: Privileged role management**\
**Package: Finance Toolbox**\
**Experimental: No**

### Overview
## Privileged Role Management

### Overview
The **Privileged Role Management** (PRM) feature offers advanced security role management capabilities designed to enhance the security and compliance of D365 F&O. This tool leverages request-based workflows to manage and control privileged roles within the system, enabling enhanced IT Service Management (ITSM) processes and incorporating rule-based checks based on the F&O workflow engine.

### Key Functionalities
- **Self-Service Role Request:** Empowers users to request access to specific roles through a self-service portal, streamlining the process and reducing dependency on IT administrators.
- **Request-Based Role Assignment:** Users can request access to specific roles, which are then subject to approval workflows, ensuring that role assignments are appropriately reviewed and authorized.
- **Workflow Approvals:** Seamlessly integrates with the F&O workflow engine to automate and streamline the approval process, reducing manual intervention and the potential for errors.
- **Configurable Available Security Roles:** Allows administrators to configure which security roles are available for selection, ensuring that only relevant roles are displayed to users and service desk staff.
- **Enhanced ITSM Processes:** Improves ITSM by integrating role management with IT service processes, ensuring that access control is tightly coupled with service management and operational practices.
- **Rule-Based Checks:** Implements rule-based checks based on the F&O workflow engine to enforce policies and requirements, such as ensuring a ticket has been specified on the request before it can proceed.
- **Enhanced Security:** Provides a robust framework for managing privileged roles, minimizing the risk of unauthorized access and enhancing overall system security.
- **Audit and Compliance:** Facilitates audit trails and compliance reporting by maintaining detailed logs of role assignment requests and approvals.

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

### Request creations

Role requests can be made in two ways:
* **Common:** Create request for own user (Self service role request)\
`Common / Privileged role management / Role requests`
* **System Administration:** Create requests for all users (Service desk role request)\
`System administration / Inquiries / Privileged role management / Role requests`
![image](https://github.com/user-attachments/assets/f55582da-7d10-4b95-88af-5ae2fcb4da2f)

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

### Workflow

The workflow for PRM is called "User role request" and can be found using the following path:
`System administration / Workflow / User workflows`

The workflow types has the following actions available
* **Approval:** Normal workflow approval
* **Automated task:** Approve role
* **Automated task:** Deny request

![image](https://github.com/user-attachments/assets/cc29e0db-21d7-4747-8ee0-41a0a9f3f6e6)

### Processor batch job

The following batch job must be enabled for automatic assignment and expiration of roles:
`System administration / Periodic / Privileged role management / Privileged role management processing `
![image](https://github.com/user-attachments/assets/e9e90427-6af2-4e33-b156-b8376df1b29d)


