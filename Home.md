The goal is to create an online repository of Massachusetts Courts "Lawyer for the Day" programs, and allow easy sharing of that information between organizations.

The first pass of this project will focus on making available Lawyer for the Day information, but in the future can be extended to other legal resources.

## To-do list
View the most current to-do list on our Trello Board: https://trello.com/b/CoCoODUu/massachusetts-lawyer-for-the-day-programs

* Add a "date reviewed" field.  Have this field update when the "review" button below is clicked. Review button will available on program edit or view pages. "date reviewed" also gets updated any time the program is updated.
* Flag on the read only view that indicates that record was reviewed and is current
* Make Court a dropdown or autolookup field. Look at mass.gov for court list.
* Financial eligibility field:  picklist must qualify as low-income/ no financial eligibility requirements.
* Other eligibility have a picklist with multiple choice, then a field that is a text box for other.  List: Services for tenants only; Services for landlords only; Serves both landlords and tenants; Services for debtors only; 
* Copy button to replicate a service
* Training field:  Provided, Required
* Notifications of changes: send email to a list of administrators when updates are made 
* Option to  add additional coordinating organizations (the way there is an option to add additional contact numbers). 
* The date field needs to be able to accommodate dates that don't happen every week, e.g., first monday of the month, or specific dates during the year
* Volunteer capacity:  Insufficient/ Sufficient/ Excess/ Available to Assist (DONE)
*Instead of contact numbers, and email, for purposes of information that clients need, have a field called "Additional contact info for the public -- text box  Add instructions -- this field can be used to give the public additional information about how to contact the program (e.g. phone, email) or apply for  help)  Delete current "application process field".
* need to group fields
* Site not working on IE11, try polyfill fix: https://stackoverflow.com/questions/45630084/object-doesnt-support-property-or-method-assign-ie11-while-using-angular4
*need to add field to indicate who updated the record, and their email, but make it clear that this will not be published
* Appointment required (DONE)
* Have a Services provided field with this picklist: Legal advice and/or information; Help with court forms and documents; May file limited appearance courtroom representation; Referrals to other service organizations; Help identifying legal issues; Limited representation in mediation (DONE)
* Change Organization to Coordinating Organization (DONE)
* Logging changes. Updated By field: Email of user entering data (DONE)

## Resources

Sample data:
https://www.masslegalservices.org/content/vlp-boston-housing-court-lawyer-day

Open Referral API:
https://openreferral.org/

Human Services Data API specification:
https://openreferral.org/version-1-1-of-the-human-services-data-api-specification-technical-post/

API Implementation:
* https://github.com/adopta-agency/open-referral-api (implementation of HSDS v1.1, to be used for this project): This API prototype is a full application. It is a Amazon Aurora (MySQL compliant) database, with the API running on AWS EC2 Linux instance running Apache, coded in PHP 5.3. The prototype is currently going through an overhaul in support of version 1.2. Once done, there will be a live version, as well as a sandbox version. The code for the entire API will be available on Github for forking and download.

Older Implementations
* https://github.com/codeforamerica/ohana-api (implementation of an older version of the API)
* https://github.com/benetech/LegalServicesFlorida

## Project Specifications
Required UI fields for data entry, with an example:

**Organization**
Volunteer Lawyer Project

**Description**
A civil legal services program

**Program**
* Lawyer for the Day
* Individual representation

**Service**

Name:
* Housing Court Lawyer for the Day - Private
* Housing Court Lawyer for the Day - Public
* Probate Court Laywer for the Day - e

Alt Name:
* Housing Court Lawyer for the Day
* Housing Court Lawyer for the Day
* Probate Court Laywer for the Day

Description:
* Volunteer lawyers help fill out forms and do limited representation
* _clone_
* _clone_

Eligibility:

Financial -
* 200% federal poverty level
* _clone_
* _clone_

Geographical -
* Boston
* Boston
* Cambridge

Age -
* Any
* Any
* Any

Other - 

Homeless,


***

*** Veterans, etc.

