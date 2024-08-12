**Feature: Exchange Rate Provider - Norges Bank**  
**Initial Release: August 24**  
**Feature Name: None**  
**Package: Finance Toolbox**  
**Experimental: No**

## Exchange Rate Provider - Norges Bank

### Overview

The exchange rate provider utilizes Norges Bank's data warehouse for statistical data.

- Supports all dates returned by the data warehouse.

![image](https://github.com/user-attachments/assets/2ef04e73-39ae-44a5-adf3-9a20cbadf422)

### Limitations

Currently, the provider only supports rates in units and hundreds. If the data warehouse returns rates in other units, it will fail.

### Currencies

By default, the exchange rate provider returns all exchange rates for a given period. However, customization is possible by manipulating the endpoint URL, as long as the locale is set to `EN` and the format is `CSV`:

`https://data.norges-bank.no/api/data/EXR?format=csv&startPeriod=%1&endPeriod=%2&locale=en&bom=include`

`%1` = StartDate  
`%2` = EndDate


- Norges Bank Query Builder: [Norges Bank Querybuilder](https://app.norges-bank.no/query/#/en/currency?frequency=B)
