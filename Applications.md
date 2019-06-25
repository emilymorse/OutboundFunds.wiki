An Application object and external facing Application form is not a part of the Outbound Funds package yet. While we continue to prioritize and determine the future roadmap of the package, we have provided a list of possible application tools, considerations for selecting a tool, and some configuration suggestions. 

**Application Tool Options**
* [FormAssembly](https://www.formassembly.com/) (or [other Salesforce AppExchange Survey products](https://appexchange.salesforce.com/appxstore?filter=a0L3000000OvSOgEAN))
* Survey Software with Salesforce Integrations (e.g., [Survey Gizmo](https://www.surveygizmo.com/survey-software-features/salesforce/))
* [SurveyMonkey Apply](https://apply.surveymonkey.com/)
* [Fluid Review by SurveyMonkey](https://fluidreview.com/grant-management-software/)
* [EASY](https://github.com/SalesforceFoundation/EASY-Open-Source-Solution) Application Solution (open source from Salesforce.org; connects with a community)
* Salesforce Community (see [Portal](https://github.com/emilymorse/OutboundFunds/wiki/Portal) documentation) 
* Visualforce Pages

**Considerations for Selecting a Tool**
1. Budget - each tool has a different pricing structure. Balance your needs with your budget.
1. External Accessibility Needs - do you need a portal solution or do you need a form solution?
1. What functionality do you need? 
    1. Connection to Salesforce (to create records and map fields)
    1. Design Flexibility - how flexible is the form design? 

**Configuration Suggestions**
1. If you already have an existing form/application tool, 
    1. Create a Lookup on the existing Application object to Funding Request.
    1. Add the Application Related List to Funding Request Page Layout(s).
    1. Create a Process Builder that will create a Funding Request record when an application is submitted.
1. If you do not have an existing/application tool,
    1. Create an Application object to store responses to application questions.
    1. Create a Loookup on the Application object to Funding Request.
    1. Add the Application Related List to Funding Request Page Layout(s).
    1. Create a Process Builder that will create a Funding Request record when an application is submitted. 

FormAssembly: [Recommended Configuration](https://drive.google.com/file/d/1-OlrRCLGeJC7jeqPRoJEGvDbuc8DC94n/view)

EASY: [Recommended Configuration](https://docs.google.com/document/d/1FIIkQPxRIHl8pOtPIfKsKgaJVAQjdunqE4dwtT4WhcU/edit?usp=sharing)