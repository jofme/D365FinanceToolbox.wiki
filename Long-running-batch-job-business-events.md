**Feature: Long running batch job business events**\
**Initial release: July 24**\
**Feature name: Finance Toolbox: Long running batch job business events**\
**Package: Finance Toolbox**\
**Experimental: No**

## Long running batch job business events

### Overview

This feature opens up for having an event-based trigger for batch jobs that takes longer than expected to execute.\

### Security roles

**Finance Toolbox: Maintain system administration**\
Role that enables configuration and execution of Finance Toolbox technical workloads\

### Configuration

The following fields will be added to the batch job:\
![image](https://github.com/user-attachments/assets/2450844a-e7ab-4cd3-bd66-a60bd74e4c93)

Configuration happens on the batch job, under "BusinessEvents"

![image](https://github.com/user-attachments/assets/594beee9-32cb-4bae-b3bf-6089e9f9f428)

The following batch job will trigger the event:\
`System administration / Periodic / Business events / Process events for batch job duration`\
![image](https://github.com/user-attachments/assets/c1520235-8156-4358-81b0-e65fc2c10418)


The event that gets triggered:\
![image](https://github.com/user-attachments/assets/8f69884a-654c-4c97-897a-120d697b2c18)
