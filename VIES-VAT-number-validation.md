**Feature: VIES VAT number validation**  
**Initial Release: August 24**  
**Feature Name: Finance Toolbox: VIES validation**  
**Package: Finance Toolbox**  
**Experimental: No**

## VIES VAT number validation

### Overview

The VIES VAT number validation feature is a feature that enables companies to verify the validity of VAT numbers for companies domiciled in the EU using the VIES VAT number validation service. This can be done both at the time of creation and through periodic checks.

This feature includes facilities for documenting all VIES VAT number checks performed, and if required, it can automatically block customers or vendors with invalid or non-active VAT numbers.

**_Notice: This feature does not support multiple VAT registration numbers, and VAT numbers on addresses; This is scheduled for the September 24 release_**

[You can read more about VIES here](https://ec.europa.eu/taxation_customs/vies/#/help).  
Please note the limitations stated on the help page, including actions that are considered abusive and the availability of the VAT databases.

After enabling the feature, several new fields will appear in the application.

<img width="794" alt="image" src="https://github.com/user-attachments/assets/e0de2a7c-8242-407f-917a-cba094a7afad">
<img width="1596" alt="image" src="https://github.com/user-attachments/assets/8b5192cf-a4ef-45f1-a894-a334aa37813f">
<img width="1590" alt="image" src="https://github.com/user-attachments/assets/b8c84541-ede4-4ac3-b598-37e25c686031">

### Security roles
***
**Finance Toolbox: Administer VIES VAT numbers**\
Grants the ability to administer and invoke jobs related to VIES VAT number validation

### Setup
***

Before the VIES feature can be used, several parameters need to be configured.

The parameters can be found using this path: `TAX - Setup - VIES - VIES parameters`

![image](https://github.com/user-attachments/assets/54562974-c85f-45f7-b7ce-d0cdbeb2be48)

* The different VIES endpoints can be found in the **ENDPOINTS** group. These are defaulted but can be modified if needed.  
* **BLOCK POSTING FOR INVALID VAT NUMBERS** controls the blocking if the customer or vendor has a VAT number that the VIES check returned as invalid.  
* **VALIDATE ON** controls whether a validation occurs when a new record is created in the `TAX Exempt Numbers` form.  
  In addition to the status being updated, an infolog message will inform the user about the validity, name of the entity, and the entity's address. This can be used to ensure that the business has specified the correct VAT number.


***

![image](https://github.com/user-attachments/assets/dcfaa59e-de6b-4b30-aa7c-5273c046e146)  
Member states control the countries/member states that are enabled for VIES.  
The first time you open the tab, it will be empty. Click on **Reload member states** to fetch the available countries.

***

![image](https://github.com/user-attachments/assets/faee2d1b-2e33-4965-bcb3-7e70189762d8)  
Number sequences must be configured if you want to perform periodic VIES check runs.

### Periodic VIES Checks
***

Periodic VIES check runs consist of two parts: the batch job itself and the result page of the VIES check runs.  
The finished VIES check runs can be found using this path: `Tax - Inquiries and reports - VIES - VIES VAT number checks`.

![image](https://github.com/user-attachments/assets/6defe342-f483-4440-9a26-dcb5ab0f6a81)  
![Screenshot 2024-08-13 at 20 25 51](https://github.com/user-attachments/assets/3429175f-9a65-4299-8e64-fcf0486d24a7)

Alerts on VIES runs can be made either with a custom alert or a business event on the entity for the VIES VAT number check table.

***
The batch job for periodic VAT checks can be found using this path: `TAX - Periodic tasks - VIES - Validate VAT numbers`

<img width="478" alt="image" src="https://github.com/user-attachments/assets/c85b12f0-3eb5-4ddb-811b-4e3cda77d26b">

**Check older than days** only checks VAT number that haven't been check for X number of days.

**VAT numbers to check** restricts the number of VAT numbers that are checked in a single run. This is to avoid having the batch job check a large number of VAT numbers, and possible get the F&O instance blacklisted

The batch job will automatically mark the VAT numbers either as valid or invalid.

If you want to restrict the checked VATR numbers to only ones on active customers or vendors, click on filter, joins and Add. Then you can add the customer or vendor tables and add relevant ranges.

<img width="457" alt="image" src="https://github.com/user-attachments/assets/4bc3b561-00f2-4b13-a400-2015e1a605c0">
