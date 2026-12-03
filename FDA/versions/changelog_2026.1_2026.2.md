Changelog FDA Standard Zone version from 2026.1 to 2026.2:

# Work in progress (only avaible on UAT)

# Since release Data Analytics 2026.15

### Tables added:
* Added table sz_constructionaccount_declaration
* Added table sz_financingsubgoal

### Columns Added
* Added extra fields in table sz_counterparty
    - firstname
    - initials
    - surnameprefix
    - surname
    - nationality
    - maritalstatus
    - divorceddate
    - telephoneprivate
    - telephonemobile
    - telephonework
    - emailaddress
    - identificationtype
    - identificationnumber
    - identificationexpirydate
* Added extra fields in table sz_collateral_object
    - leaseholdiseverlasting
    - canonannualamount
    - percentageforrent
* Added extra fields in table sz_counterpartyrating
  - referencedate
* Added extra fields in table sz_facility
  - firstmonthlypayment
  - netrentalincomedebtyield

# Since release Data Analytics 2026.16

### Tables added:
* Added table sz_periodicstatement_futureobligationdepot

### Columns Added/Changed
* Change in table sz_periodicstatement
  - Added column totalclosingfee
  - Delete column totalothercostspaid

* Change in sz_periodicstatement_agreementlevel
  - Added column totalclosingfee
  - Delete column totalothercostspaid

### Columns Added
* Change in table sz_fundingaccount
  - accountnumber
  - description
  - typereferenceid
  - typename
  - category
  - startdate
  - enddate
  - creditbaseinteresttype
  - creditadjustment
  - debitbaseinteresttype
  - debitadjustment
  - debitlimitamount
  - debitlimitinterestratesurcharge
  - informtaxoffice
  - lowerboundamount
  - upperboundamount


# Since release Data Analytics 2026.17

### Tables added:
* Added table sz_counterpartyreferenceid 

### Columns Added/Changed
* Added columns in table sz_financialstate 
  - firstarrearsdate
  - latestarrearsstartdate
  - arrearssolveddate
  - arrearsamount1monthago
  - arrearsamount2monthsago
* Added columns in table sz_financialstate_agreementlevel 
  - firstarrearsdate
  - latestarrearsstartdate
  - arrearssolveddate
  - arrearsamount1monthago
  - arrearsamount2monthsago


# Since release Data Analytics 2026.18

### Tables added:
* Added table sz_agreement_tags 

### Columns added
* Added column mutationtype in table sz_agreement
* Added column mutationtype in table sz_collateral
* Added column mutationtype in table sz_collateral_object

# Since release Data Analytics 2026.19

### Columns added
* Added column disbursementaccountreferenceid in table sz_fund_facility_participation
* Added column interestaccountreferenceid in table sz_fund_facility_participation
* Added column repaymentaccountreferenceid in table sz_fund_facility_participation

* Added column balancezerodate in table sz_financialstate

# Since release Data Analytics 2026.20

### Columns added
* Added column operationalcosts in table sz_collateral_object
* Added column existingannualinterestexpense in table sz_collateral_object
* Added column existingannualrepayment in table sz_collateral_object
* Added column tenantformattedreferenceid in table sz_collateral
* Added column tenantformattedreferenceid in table sz_collateral_object_taxation

### Columns Changed
* Column referenceid in table sz_collateral is now filled with a GUID instead of an INTEGER
* Column referenceid in table sz_collateral_object_taxation is now filled with a GUID instead of an INTEGER
* Column processnumber in table sz_collateral_object_taxation is now added to the primary key of this table