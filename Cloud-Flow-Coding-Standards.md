# Introduction

The purpose of this guide is to provide coding standards to be used in Power Automate. This will cover creation of flows, layout/design, coding, naming conventions and more. This is a living document and will change over time as new features are implemented or better standards are defined. As with anything, peoples opinions may differ and I've taken feedback and updated this based on their ideas. I'm happy to have discussions about improvements to this framework.

# Flow Creation
Flows should be created inside a solution wherever possible. This will enable ALM using modern tooling. Solutions do require Dataverse environments.
When creating a flow, the flow should be named:


* **Trigger Table Name (CUD) – Description of flow**


This format allows makers to see all flows triggered from a specific table, this is extremely useful when troubleshooting. Adding in the table suffix of (CUD) Create, Update, Delete; also allows people to see under what circumstances a flow triggers. This allows you to skip over flows that only trigger on delete, if you know the flow you are looking for runs on create.

| Good Example | Good Reason | Bad Example | Bad Reason |
|--------------|-------------|-------------|------------|
| Events (C) – When event created, add to events calendar| Can identify the trigger table and trigger event, also what the flow then does | when a row is created, updated or deleted, add a row| Does not identify the table or trigger, so no idea where this is triggered from inside an app unless you click into the flow| 
| Manual Trigger – List flows in Environment| Identifies this is a manual trigger and the flow action|Button->List flows in Environment, Compose| Poorly formatted, include actions automatically in the name that aren't relevant to the whole flow|





If data sources other than Dataverse are used, consider including a prefix of the data source. E.g.

| Good Example | Good Reason | Bad Example | Bad Reason |
|--------------|-------------|-------------|------------|
|EX Forms Response (C) – When response added, email account manager| Identifies the data is stored in Excel via Microsoft Forms| When a Response is added, email account manager| Does not identify the data source|
|SQL Scheduled flow – Execute Stored Procedure, get Contacts| Identifies SQL as a data source and that this is a flow that runs on a schedule| Execute stored procedure, get contacts, do this nightly| Does not identify the data source, and the cadence of the flow is obscured at the end of the name, instead of at the start| 

This is also useful if your solution contains a mix of flows from various data sources.

You should also consider the size of your organisation and how many apps will be developed in a single environment. If a large organisation will create multiple apps in a single environment, it might be best to prefix a flow the the App they are triggered from or belong to E.g.

| Good Example | Good Reason | Bad Example | Bad Reason |
|--------------|-------------|-------------|------------|
|EA (CU): Events – When event created or updated, add to events calendar| EA is the acronym for Events App, this identifies which app this is connected to| Events – When event created, add to events calendar| Identifies the table this flow runs from, but not the application|
|SA (U): Opportunity - When Opp estimated closes in the past, create a task for owner| Identifies the app as the Sales App that this flow connects to. The Opportunity table may be used across multiple applications, but this may only be triggered from this application| All Applications - Opportunity - When Opp estimated closes in the past, create a task for owner| States all apps use this flow, but if that is the case, the prefix of application is not needed|
|CA: Power Apps - Create ICS file for download| Identifies this flow running from the Calendar App| Create ICS file for download| Does not identify the application or the source|

In the above examples, EA = Event App, SA = Sales App, CA = Calendar App.

Child flows, triggered from Parent flows, should be labeled as such so that you can quickly Identify them. E.g.

* **Child - Retrieve data from API**

After a flow is created, the description in the flow details screen should be updated. This should include the date, a version number, the person who created/update the flow and the purpose. E.g.

| Good Example | Good Reason | Bad Example | Bad Reason |
|--------------|-------------|-------------|------------|
22/12/22 MCJ V1.0 – Initial Release| Date formatted, initials of person that did the work, small note of work completed.| Today - created flow| No date of when the flow was finished, no initials of person that created it.|
|15/01/23 MCJ V1.1 - Updated error handling, added notifications #12 #32| Includes links to Jira/ADO tickets, that contain more information of what is features were added to the flow| Blank| No details of what the flow does, who built it, when it was edited etc|


![2023-02-14_11-18-15](https://user-images.githubusercontent.com/60160115/218721941-9320d16e-e1b7-4104-937f-2f30e7b03c9f.png)


This does not need to be done for every update, but for major changes to a flow that will be deployed to production, it is a good idea to update this. The Description field does have a limited number of characters, so if you reach this limit, considered updating previous entries to be more succinct or moving your version history to a Compose Step inside the flow itself. A compose step will consume an API call when the flow is run, meaning for high volume flows, this will not be ideal and updated the description would be a preferred method.

If you are using Azure Dev Ops, Jira or another tool for agile development, you can include the story/PBI reference in the description, as the ticket may contain more information than you can fit inside of the description. This allows developers to understand the reason for the flow, the change to the flow or back ground information that might be relevant if more changes or support is required. Furthermore, you can create flows that pull descriptions of flows into Azure DevOps Wiki pages, so using numbers formatted as #1234 translates to user story titles.

If this is a Child flow or a Parent flow, it is a good idea to put the name of the Child/Parent flow in the description. This saves time by preventing people from having to open Flows and find where a child flow is triggered to get the name, or search round looking for which parent flow triggers the child flow. If you have a large number of Parent flows, you may also consider putting "Parent" in the flow name to save time.

# Flow Trigger
Flows can be triggered based on events in data sources, manually, on a schedule or from another flow. Limiting the number of runs of a flow will reduce the API calls, reduce load on servers and make your applications run better. You should implement Trigger Conditions or Filter Rows, depending on your data source.

Each data source is different, so filtering the trigger will be dependent on that. Dataverse has Filter Rows on the main trigger screen, whereas SharePoint does not, but you can implement a Triggering Condition by going to the settings of the trigger and writing the oData expression there. 
As Triggering Conditions are not visible unless you look at the settings for a trigger, when a Filtering Rows (or similar) is available, this should be used; when a Triggering Condition is used, a Note should be added to the trigger with details of the condition.
The Flow trigger should be renamed to describe when the flow will trigger. E.g.

| Good Example | Good Reason | Bad Example | Bad Reason |
|--------------|-------------|-------------|------------|
|When an account record is created| Keeps details that the trigger is based on a create, update or delete trigger and identifies the table| When a row is created, updated or deleted| Does not identify the table this is triggered from|
|When a new Invoice is uploaded| Details the action the person is doing, outside of a CUD action and the type of document| When a file is created in a folder (deprecated)| Doesn't detail the type(s) of files created and uses a deprecated trigger|
|When a contact’s telephone number is updated| Identifies the table and the column that triggers the flow| Contact Telephone| Too generic, and doesn't specify the CUD action|


# Flow Actions
Flow actions should be renamed as they are being created. If you write an expression manually and then change the name of an action later, you will need to update that expression in every place it is being used. This is not the case for dynamic content, but this practice should be followed regardless.
An action should be renamed while still indicating the type of action that it is. As there is no way to define what an action is, a portion of the original name should remain. E.g.

| Good Example | Good Reason | Bad Example | Bad Reason |
|--------------|-------------|-------------|------------|
|List Rows – List Account Records| Identifies the action and the table the action is performed on| List Rows| Does not Identify the table|
|Get Row – Get Contact Record| Identifies the action and the table the action is performed on| Find Contact Record| Does not maintain the action used|
|Update Row – Update Opportunity record with customer data| Maintains action, identifies table and details what the action will do| Change Opportunity to include Account Number, Telephone Number, address...| Doesn't maintain the action name and includes too much information|

Notes can be used on actions to explain where this action is being used elsewhere in the flow; this is particularly useful if you have large flows and are unsure if altering this action, could have consequences elsewhere. You can also use notes to copy the original action name, if you need to rename the action extensively but want to maintain a record of what the action used is.

Comments are less visible than notes, as comments are the Microsoft 365 collaboration-esque design, which are stored in a Dataverse table. Not only does this mean you need to have a Dataverse environment to use them, but there are no visual indicators of a comment unless your click on Comments, so Comments can be used for collaborating on a flow, but Notes should be used for useful information about the action. Comments are also left behind in the developer/previous environment, as they are stored in a table and Dataverse solutions to not include data, Notes are part of a flow definition and are always brought through.

# Variables
Variables need to be initialised before they can be used, this should be done at the start of a flow. The name of the variable should be prefixed “var” and then the name of the variable. E.g.

| Good Example | Good Reason | Bad Example | Bad Reason |
|--------------|-------------|-------------|------------|
|varUserID| Prefix identifies it as a variable, description identifies it's the user's ID|User| Unclear that it this is a variable and that this is an ID for a user|
|varCountOfRows| Prefix identifies it as a variable, description identifies it as a number| IntRows| Uses data type variable and doesn't specify this is a count of the rows|

Although they do appear in their own section when picking dynamic content, prefixing these will help when writing expressions that include variables. Coding languages like JavaScript and CSS have typically used var for declaring variables as these are functions. Some coding languages prefix with the data type. While prefixing with data types is a good idea in some instances ([See Environment Variables](https://github.com/MattCollins-Jones/PowerAutomateArtemisFramework/wiki/Cloud-Flow-Coding-Standards#environment-variables)), prefixing with var easily identifies it as a variable and is consistent with approaches in JS and in some best practices instances, Power Fx. Giving all variables the same prefix would allow for intellisense to find them easily, so while this isn't in the product today, it might be in the future. With these variables being at the top of the flow, it is easy to open them and find their datatype without the need for them to be prefixed with it.

Variables need to be initialised first before they can be used, they cannot be initialised in a Scope or certain other controls. Therefore, it is best practice to initialise all your variables at the top of the flow, grouped together.

# Scope
Scopes allow you to group several actions together, this can help users quickly and easily navigate around a flow, especially larger flows. As actions are grouped, a Scope can enable a Try-Catch error handling method, without the need to configure this per action. Your first scope contains a series of actions where you are trying to create/update/delete data, the following scope contains error handling (logging to a Dataverse table/Azure table/SharePoint List, sending emails/notifications etc) and this step only runs if the previous scope fails or times out. 

![2023-02-07_09-47-03](https://user-images.githubusercontent.com/60160115/217210019-23d0d23e-77f8-4122-a50c-3951e2a057d4.png)


If possible, you should split your Scopes to relevant actions or logical actions and use Try-Catch on these. For example, a Scope that calls an API and retrieves data, then a Scope that writes the data to a Dataverse Table. This allows you to easily see which set of actions failed, if it’s the API you can investigate that, else if it’s the Dataverse table, you can investigate that; no need to open up the scope and look through a dozen or so actions to find the failure.

# Expressions
Expressions can be written using formulas to manipulate data, do data validations and write conditions. It is recommended to use the experimental editor wherever possible (Experimental at the time of writing this) so that you can easily read and update the Expression over multiple lines, instead of a single line.

When using this, it is possible to indent your code for easier reading. You cannot do this on the standard editor.


![2023-02-07_08-52-05](https://user-images.githubusercontent.com/60160115/217197738-773cda81-285b-423e-a70c-400c4f2b974e.png)

Becomes:

![2023-02-07_08-51-44](https://user-images.githubusercontent.com/60160115/217197678-d2c22652-b1fb-4ce5-a07f-ee48301454eb.png)


While the above example is basic, when you have bigger expressions or nested IF statements, it can easily become difficult to understand the code without indentation.

Keyboard shortcuts are available to indent code:

* **Ctrl + ] – Increases the indent**
* **Ctrl + [ - Decreases the indent**

Each Action in Power Automate consumes an API call, so if you use an action like Convert time zone, instead of the function that does the same thing, you are increasing your API calls per flow and could lead to throttling for bigger flows/environments/organisations. To reduce API calls, Expressions should be written directly in the Action being used for the Expression.

However, sometimes this does not make it easy to understand or to update. For example, you are building a FetchXML query which could contain multiple columns and values and you need to get the column, see if it’s blank, if it’s not then add the value and concatenate the FetchXML and then insert that into a List Rows action for Dataverse. Putting all that as several expressions in a single action would be difficult to maintain. Breaking them into smaller Compose steps and then adding just the output of those compose actions to your List Rows Action, would be better.

`if(or(equals(body('Parse_JSON')?['Payload']?['Widgets'],null),equals(body('Parse_JSON')?['Payload']?['Widgets'],'')),null,concat('<condition entityname="Widget" attribute="mcj_widget" operator="eq" value="',body('Parse_JSON')?['Payload']?['Widgets'],'" />'))`


![2023-02-07_09-21-38](https://user-images.githubusercontent.com/60160115/217203852-70c9b882-1b93-422a-894b-3e0392002473.png)



Additionally, you can avoid unnecessary Apply to Each loops using expressions, as they look messy and it’s harder to maintain. If you only have a single row coming from an array, consider an expression like:

`first(outputs('List_Rows_Action_Name')?['body/value'])?['contactid']`

# API Calls
When designing a flow that will be used in an organisation, you should consider the API calls inside a flow. Building several large flows that runs thousands of times a day and have hundreds of actions, will very easily take an organisation over its API entitlement and can lead to throttling or additional costs.

Each action in a flow is 1 API call, so reducing the number of actions, as mentioned in the previous section, is good practice. Apply to Each loops are a good example of how API calls can increase significantly.

If you have an Apply to each loop with 5 actions inside of it, and you loop through 10 records, the API calls for the Apply to each loop will be 50.

# Error Handling and logging
If a Flow is critical to an organisation, it should be created with Error handling. Error handling is the process of creating a method to do something when the flow errors. This could be sending an email or a Microsoft Teams/push notification, creating a record or retrying the same action later. However, you decide to do the error handling, you should ensure it is robust and covers all the actions in a flow.

As mentioned in the Scope section, Scopes can be used to group actions together, so when creating error handling, it is simple to catch an error if one occurs inside a scope and then perform an action. You should split your scopes and error handling into logical sections, so 1 scope for calling an API, 1 scope for creating record, 1 scope for Uploading Documents to a Document library, and 1 scope for each of these scopes so a total of 6 scopes. Each error handling scope should have a similar name to the action scope. E.g., ScopeAPI and ScopeAPIFailed.

Errors should be logged somewhere for admins to review flows that have error'd/failed/cancelled/timed out. You can store flow runs in Dataverse or an Azure table and for more business critical flows, it might be worth setting up notifications from push notifications on phones to emails. This practice should be used sparingly, as an influx of notifications or emails will tend to be ignored, so keep this for business critical flows that need to be reviewed quickly, for all other flows, a dashboard that can be viewed periodically is the best idea.

There is a preview feature that will store flow runs in Dataverse and this may supersede the above paragraph once it is generally available.

# Environment Variables
Environment Variables should be used parameter keys and values to be consumed in Flows or Apps to ensure healthy ALM processes. This should be things like simple configuration data, data sources where these are configurable like SharePoint, or other information that could be useful in flows. Environment variables should not be used to store passwords, API keys or other private keys. These should be handled in other technologies including but not limited to Azure Key Vault. However, storing the name of a key, then retrieved through the Key Vault connector is fine, but other methods like the Dataverse bound action, are also available.

Unlike the [Variables](https://github.com/MattCollins-Jones/PowerAutomateArtemisFramework/wiki/Cloud-Flow-Coding-Standards#variables) section of these coding standards, Environment Variables should be formatted with a prefix of the data type and a description. Environment Variables values are not easily accessible in a flow or in solutions if they have been removed before deployment (although they can be found in the Dataverse tables or Default Solution) so this helps makers identify the variable they will be working with.

| Good Example | Good Reason | Bad Example | Bad Reason |
|--------------|-------------|-------------|------------|
|StrTestEmail|Identifies the data type being String, description indicates this is a test email address|Email|Data type is implied but not explicit, no details of what the email is for|
|JSNConfig|Identifies this Environment Variable as being JSON, description indicates this is configuration data|varConfig|Does not identify the data type so will need to be reviewed before it can be used|

Using JSON to create configuration data that can be used across multiple flows is useful, as it prevents the creation and maintenance of multiple environment variables to do the same thing. E.g.

`{
"SendEmail":true,
"APIVersion":"1.12.3.2",
"TestEmail":"MCJ@FakeEmail.Com",
"TestAge":32,
"LiveOrTest":"Live"
}`
 
The above example prevents the need for 5 different Environment Variables to be created. The JSON can be parsed at the start of each flow or a function can be written to extract the values, but parsing the JSON is easier for most users and makes building and maintaining the flow more accessible. Writing an expression to get a value from this object, use:

`parameters('JSNObject (mcj_JSNObject)')?['APIVersion']`

# Service Accounts and Service Principals
Service Accounts or Service Principals should own all flows that are critical to business usage. Named user accounts should never be used to own a Flow. This is due to people leaving the business and the extra administration involved in finding these flows and changing the ownership and connections.

If the Service Account or Service Principal (application user) owns the flow, they also need (not technical limitation, but a best practice) to create/own the connections, where possible. You can share the connections with the Service Account/Service Principal, but if the person leaves, the connection will need to be recreated, so should still be avoided.

You can create an Application User in Dataverse and Synchronise it with a Service Principal and have that account own the flows, this allows the flows to consume API calls at a higher volume than the per user accounts API. However, having an Application User (Service Principal) own a Flow, means that the flow will require a Power Automate Process license, as there is no actual user owning this, therefore it is unlicensed. Flows that require a higher API threshold will need a Power Automate Process license regardless, it’s important to consider this when architecting your flow patterns and license requirements.

Flows that run in the context of a Dynamics 365 Application, where Dynamics 365 Enterprise or Professional licenses have been purchased, can be owned by Service Principals/Application Users without requiring additional licenses and have a higher API limit.

Most larger organisations, where a Power Apps Premium License is purchased for most/all users in an organisation, a combination of Service Accounts and Service Principals should be used. Service Accounts should own the flows (in the context of an App, so licensing is adhered to) while the connections inside the flows should be Service Principals, where this connector can use Service Principals, for example Dataverse supports Service Principals whereas SharePoint does not. 

This method would provide the greatest benefit for small to medium organisations, as a Service Principal is more secure than a user account and can be unaffected by MFA but runs in the context of a Power Apps Premium license. The flow will consume the Service Accounts API limits, so for large organisations with large flows that consume a lot of API request per run, consider Power Automate Process licenses and Service Principal Owners.
Large to Enterprise organisations, where API throttling is a concern and cost is not, should consider the switch to Service Principals to own the flow and connections. This option is often too pricey for smaller organisations but large to enterprise will mostly be using premium features and may require tens of thousands of flow runs; these will likely outweigh the additional costs.
The below table should be used as a guide only when considering flow account architecture.


![SPSAReconmendations](https://github.com/MattCollins-Jones/PowerAutomateArtemisFramework/assets/60160115/71ec141f-ccb7-4d01-9393-bdd827d0ac8e)

The table above has several squares that are neutral, meaning these can be used if cost or other factors are not an issue, but likely the recommended alternative will be used instead. A combination of the recommended and acceptable can also be achieved in some circumstances, if the architecture, including cost, security, scalability have all been considered. This is a guide only, it should not be used to prove or disprove licensing and when in doubt, always check with Microsoft or a Microsoft Partner for licensing and architecture adherence. 

For organisations where flows in an environment would connect to multiple data sources, some which can be connected to via a Service Principal and some where they cannot, taking a Service Account only approach might be the best solution for that particular flow for both connections and ownership.


Service Principals should be carefully named, as with any component of Power Automate or Code. Below are some examples of good and bad naming conventions for Service Principals.



| Good Example | Good Reason | Bad Example | Bad Reason |
|--------------|-------------|-------------|------------|
|SvPr-Dataverse-Event|Identifies it as a Service Principal for Dataverse and an Events Application|SvPr-Dataverse|Does not identify which application or environment this Service Principal will be used for|
|SvPr-Dataverse-HO-Asset|Identifies the business area using this Service Principal as “HO” or Head Office. Good for larger organisations|SvPr-DV-HO-ASS|Too many acronyms, might be difficult to decipher for new people.|

Service Accounts will usually be created and follow some similar naming convention to the organisation. If the organisation does not have a naming convention, the below tables are some examples of how Service Accounts can be named for Power Platform Projects

| Good Example | Good Reason | Bad Example | Bad Reason |
|--------------|-------------|-------------|------------|
|SvAcc-UKSales PPAdmin|Identifies it as a Service account and the business unit the account belongs to.|Service-Account Admin|Generic, does not detail who the account is for or any technology.|
|SvAcc-UK D365 Admin|Identifies the business area unit and technology.|SvAcc-UKSales TimeSheet Proj - PPAdmin|Too much detail, project specific should be avoided.|


# Connection References and Connections
Connection References should be used over Connections when creating flows. Connection References allow you to build a flow and point to a connection, but not store the connection (credentials) in the flow itself. When you deploy your solution to your UAT, Test, Pre-Prod or Production environments, you will be prompted to create a connection in that environment or select an existing one. This allows you to maintain a separation between environments, ensuring they are connecting to the right data, with the correct permissions each time. 

There is no limit to the uses of Connection References, a single Connection Refence can be used many times across multiple solutions in an Environment. You may want to consider using multiple Connection References with different Service Accounts/Service Principals creating the connections, across multiple projects. Separating these can help identify flows for troubleshooting purposes if you know which solutions/flows use which credentials for the connection.

e.g., Multiple projects use the Accounts table in Dataverse, a flow is updated records multiple times incorrectly. The audit log would show the user comes from the Sales Project, not the Customer Success or Customer Service Project. Reducing the flows to look through from 100, to 10.

Flows in solutions will use Connection References by default but flows outside solutions will use Connections. If moving a flow from outside a solution to inside a solution, a Connection Reference should be created to replace the connection.

A similar naming convention should be adopted for Connection References like Service Principals. It is important to name connection references, as several can be created easily with multiple developers working on a project. Often all of these are not needed and can be consolidated for easier deployment and management of solutions.

| Good Example | Good Reason | Bad Example | Bad Reason |
|--------------|-------------|-------------|------------|
|SvPr-Dataverse-Event-2142|Identifies the connection Service Principal for Dataverse and an Events Application and a project number.|SvPr-Dataverse|Does not identify which application, environment or project this connection reference will be used for.|
|SvAcc-Dataverse-Asset92512|Identifies the connection as a Service Account, the technology and the solution/application it will be used for.|SvAcc-Asset|Does not identify the technology, making it difficult to understand what the connection reference is for when looking via a solution.|

5 random numbers and letters will be appended to the end of a Connection Reference automatically. While I’ve not included them in the examples above, you can leave them for ease or clean them up as you go, it will not have a significant impact on your flow design.


# Retry Policies

By default, actions that call an external service (an API, a connector) will retry on failure using the platform default. It's worth being deliberate about this instead of leaving it as-is, particularly for anything calling a third party.

For most connector/HTTP actions calling out to an API, an Exponential retry policy with a count of 4, a minimum interval of 5 seconds and a maximum interval of an hour is a sensible starting point. This gives a transient failure (a timeout, a 429, a blip in the other system) a chance to resolve itself without you having to build that logic yourself in a Scope.

Where retrying an action automatically isn't safe, for example sending an email or creating a record, where retrying could send a second email or create a duplicate record, set the retry policy to None and rely on your Scope/Catch error handling instead to decide what happens on failure.

| Good Example | Good Reason | Bad Example | Bad Reason |
|--------------|-------------|-------------|------------|
|Retry Policy: Exponential, Count 4, Interval PT5S| Gives transient errors a chance to resolve, sensible defaults for most APIs| Retry Policy: Default (left unset)| No thought given to whether the action should retry, or how|
|Retry Policy: None, on a Send an Email action| Prevents duplicate emails being sent on a retried action| Retry Policy: Exponential, on a Create Row action with no idempotency check| Could create multiple duplicate records if the create succeeds but the response times out|

If you deviate from these defaults for a specific action, it's worth adding a Note to the action explaining why, so the next person to look at the flow understands it was a deliberate choice and not an oversight.

# Secure Inputs and Outputs

Some actions in a flow will handle data that shouldn't be visible in the run history, this includes passwords, tokens, or other personal/sensitive data. Power Automate lets you mark an action's inputs and/or outputs as Secure, from the Settings (cog icon) on the action, which redacts them from the run history.

This is a different concern to storing secrets in Key Vault, mentioned in the Environment Variables section. Key Vault protects where the secret lives, Secure Inputs/Outputs protects what appears in the flow's run telemetry once it's been used. Both should be considered together, if you're pulling a secret out of Key Vault or an Environment Variable and using it in an action, that action's inputs and/or outputs should usually be marked Secure.

| Good Example | Good Reason | Bad Example | Bad Reason |
|--------------|-------------|-------------|------------|
|HTTP action calling an API with a Key Vault secret, Secure Inputs enabled| The secret used in the request is redacted from the run history| HTTP action calling an API with a Key Vault secret, Secure Inputs left off| The secret is visible in plain text to anyone who can view the run history|
|Update Row action writing a customer's date of birth, Secure Outputs enabled| Personal data isn't left sitting in the run history| Update Row action writing sensitive personal data, no Secure settings applied| Personal data is retained in run history for as long as retention is configured|

# Concurrency Control

Apply to Each loops run sequentially by default, one iteration at a time. This is usually the safest option, but for loops where each iteration doesn't depend on the others, you can turn on concurrency control and pick a degree (how many iterations run at once).

Before turning this on, check what the downstream system can actually handle. If you're calling an API with a rate limit of 10 requests a second, setting your concurrency degree to 5 gives you some headroom, setting it higher could just get you throttled instead of speeding anything up.

Triggers can also have concurrency control applied, this is worth considering for triggers that might fire in bursts, for example a Dataverse trigger on a table that gets bulk updated, so you don't end up with dozens of flow runs hammering the same downstream system at once.

Whatever degree you land on, it's worth noting the reasoning next to the setting (in the action or trigger's Note), so it's clear this was a considered decision and not just left on a default.

| Good Example | Good Reason | Bad Example | Bad Reason |
|--------------|-------------|-------------|------------|
|Apply to Each, Concurrency Control On, Degree 5, calling an API rate limited to 10/sec| Speeds up the loop while leaving headroom under the API's rate limit| Apply to Each, Concurrency Control On, Degree 50, calling the same API| Will likely get throttled, causing more failures/retries than running sequentially|
|Apply to Each, Concurrency Control Off, where each iteration updates the same parent record| Avoids race conditions where two iterations could overwrite each other's update| Apply to Each, Concurrency Control On, where each iteration updates the same parent record| Iterations run in parallel and can overwrite each other's changes|

## Pieter's Method

Turning on concurrency speeds up an Apply to Each, but the loop is still the bottleneck if you're using it purely to build up a variable, append to array/append to string variable actions can't run in parallel with concurrency control switched on, as each iteration needs to wait its turn to update the same variable.

Pieter Veenstra (SharePains) covers a neat way round this, referred to as Pieter's method, using a Compose action inside the Apply to Each instead of appending to a variable, then referencing that Compose's output collection from outside the loop once it's finished. As there's no variable being written to on each iteration, this plays nicely with concurrency control and can give a significant speed improvement on larger loops.

Worth a read if you're building anything that loops through more than a handful of records and currently leans on Append to Array/String Variable:

* [Compose instead of Append to Array/String Variable inside an Apply to Each](https://sharepains.com/2019/07/09/compose-apply-to-each-power-automate/)
* [The advanced Pieter's method (using it with other actions, and the concurrency speed-up)](https://sharepains.com/2020/03/11/pieters-method-for-advanced-in-flows/)

# Pagination and Large Data Volumes

When retrieving records with actions like List Rows (Dataverse) or Get Items (SharePoint), avoid just leaving these to pull back everything. Set an explicit Top Count and turn on Pagination with a sensible Threshold, rather than defaulting to "get everything".

If a flow is likely to deal with a genuinely large number of records, consider a paged approach, looping through using a paging cursor/skiptoken, rather than trying to bring everything back in a single action. This keeps the flow more predictable and avoids hitting connector limits as your data grows.

It's worth noting, in the action or the flow description, roughly how many records this is expected to deal with, so if that volume grows significantly over time, whoever maintains the flow knows to revisit the pagination settings.

| Good Example | Good Reason | Bad Example | Bad Reason |
|--------------|-------------|-------------|------------|
|List Rows – List Active Accounts, Top Count 500, Pagination On, Threshold 5000| Explicit limit set, with pagination available if the table grows beyond a single page| List Rows – List Active Accounts, no Top Count set| Will attempt to return every record with no limit, which can time out or fail as the table grows|
|Get Items – Get Open Requests, note added stating "expected ~200 rows/day"| Future maintainers know the expected volume and when to revisit the settings| Get Items – Get Open Requests, no indication of expected volume| No way to tell if current settings are still appropriate as data grows|

# Flow Run Duration and Timeouts

Cloud flows have a maximum run duration (30 days by default). Most flows won't get anywhere near this, but if you're building something that's expected to run for a long time, for example waiting on an approval, it's worth documenting this in the flow description, along with what should happen if that limit is ever hit.

Separately to the overall flow duration, individual actions calling out to an API can hang far longer than you'd want if left unconfigured. Set an explicit timeout on the action (Settings > Timeout, in ISO 8601 duration format, e.g. PT5M for 5 minutes) rather than relying on the connector's own default. A minute is usually enough for an internal/first-party call, five minutes is a reasonable starting point for a third-party API, longer than that should be a conscious decision, not an accident.

| Good Example | Good Reason | Bad Example | Bad Reason |
|--------------|-------------|-------------|------------|
|HTTP action calling an internal API, Timeout PT1M| Fails fast if something's gone wrong internally, rather than leaving the flow hanging| HTTP action calling an internal API, no Timeout set| Could hang for a long time on the connector's default before the flow moves on|
|HTTP action calling a slow third-party reporting API, Timeout PT5M, noted in the action| A deliberate, documented decision to allow more time for a known-slow API| HTTP action calling a third-party API, Timeout left on a very long default with no explanation| Unclear whether the long timeout is intentional or just an oversight|

## Long-Running Work: Async HTTP and Polling

Some processes you call out to, a report being generated, a video being transcoded, a bulk export, simply won't be ready by the time a normal HTTP action's timeout is up. Rather than setting a huge timeout and hoping for the best, this is a good use case for the HTTP action's built in **Asynchronous Pattern** support, or for building your own polling loop.

If the API you're calling supports the standard long-running operation pattern (returns a `202 Accepted` with a `Location`/`Retry-After` header), the HTTP action will handle this automatically, it polls the location on your behalf and only completes once the operation is actually finished. This is the preferred option where the API supports it, as it needs no extra actions building and no Do Until loop maintained.

Where the API doesn't support that pattern but does give you back a job/request ID you can query for status, you'll need to build the polling yourself: kick off the job, then use a Do Until loop with a Delay action and a status-check call inside it, exiting once the status comes back as complete (or failed).

A few pitfalls worth calling out if you're going down the manual polling route:

* **Always cap the Do Until with a count limit as well as a condition**, not just "until status = complete". Without this, a job that never finishes (or never returns the status you're expecting) will spin until the flow's overall run duration or the Do Until's own limits are hit, wasting API calls in the meantime.
* **Add a Delay between polls**, and don't poll too aggressively, hammering an endpoint every few seconds for a job that takes twenty minutes just burns through API calls for no benefit. A delay of 30 seconds to a few minutes, depending on how long the job normally takes, is more sensible.
* **Each poll is its own API call**, so a job that takes an hour and is polled every 30 seconds is 120 API calls, just for polling. Factor this into the API call budgeting mentioned earlier in this framework, and consider whether an increasing (exponential-style) delay between polls is more appropriate than a fixed one.
* **Document the expected duration and polling strategy in the flow description**, e.g. "polls export job every 60s, expected to complete within 10 minutes, hard capped at 30 polls". This means anyone looking at run history later understands why the flow took the time it did, and isn't left wondering if the long duration is a sign of something wrong.
* **Consider whether this really needs to happen inside a single flow run at all.** For genuinely long waits (hours, not minutes), a webhook/callback from the calling system (if it supports one) avoids tying up a flow run polling for a long period, or consider splitting the "start the job" and "handle the completed job" steps into two flows joined by a webhook or scheduled check, rather than one flow sitting in a Do Until for hours.

| Good Example | Good Reason | Bad Example | Bad Reason |
|--------------|-------------|-------------|------------|
|Do Until loop polling a job status, Delay 60s, Count limit 30, noted "job normally completes in under 10 mins"| Bounded, documented, and paced sensibly against the expected job duration| Do Until loop polling a job status with no count limit, no delay| Risks hammering the API and running indefinitely if the job never reaches the expected status|
|HTTP action using the built in Asynchronous Pattern against an API that returns 202/Location| No extra actions needed, handled natively by the connector| Manually building a polling loop against an API that already supports 202/Location natively| Unnecessary complexity when the platform would have handled this already|

# Child Flow Inputs and Outputs

The main standards already cover naming Child flows so they're easy to identify. It's also worth documenting what a Child flow expects as an input, and what it returns, particularly for anything triggered over HTTP or via Run a Child Flow.

This doesn't need to be anything formal, a note in the flow description or a short section on the linked ticket/PBI is enough, listing the fields expected in and out, which are required, and their types. This saves whoever is calling the Child flow from having to open it up and reverse engineer the schema.

If you do need to make a breaking change to what a Child flow expects or returns, treat it the same as any other significant change, bump the version in the description (as covered in Flow Creation) so it's clear to anyone still calling the old inputs/outputs that something's changed.

# Monitoring Beyond Logging

The Error Handling and logging section covers logging failures somewhere reviewable, for flows that are genuinely business critical, it's worth going a step further. Application Insights can be connected to give you proper telemetry on a flow beyond what's in the run history, and a simple Power BI report or dashboard (built from your logging table) can give a periodic view of failures, average run duration and how often actions are being throttled or retried, without needing someone to go and check each flow individually.

If you do want proactive alerting rather than a dashboard someone checks periodically, agree a sensible threshold first (e.g. more than 3 failures in an hour), and route it to a shared Teams channel or distribution list, not an individual's inbox, so it doesn't get missed if that person is away.

# HTTP Triggered Flows

The When an HTTP request is received trigger now supports an authentication parameter directly on the trigger, this should be your first line of defence, rather than something bolted on inside the flow afterwards. There are three options:

* **Any user in my tenant** – the default for new flows. Only requests carrying a valid bearer token for your own tenant will trigger the flow.
* **Specific users in my tenant** – restricts this further to named users or service principal object IDs that you list on the trigger. Use this where only one or two specific systems/service accounts should ever be calling this flow.
* **Anyone** – the old, legacy behaviour, no additional authentication, anyone with the URL can trigger it. This should be treated as the exception now, not the default, and only used where the calling system genuinely can't send a bearer token (e.g. a third party webhook that only supports a shared secret).

Where the calling system is another Microsoft Entra ID registered app/service and can obtain a token, prefer setting this to Any user in my tenant or Specific users in my tenant over building your own validation logic inside the flow, this is enforced before the flow even starts running, rather than being a Condition you have to remember to add and maintain yourself.

Whatever mode the trigger is set to, also set a proper JSON schema for the Request Body, rather than leaving it wide open or generating it once from a sample and forgetting about it. Power Automate validates the incoming request against this schema before any actions run, so a malformed or unexpected payload gets rejected up front rather than causing a confusing failure two or three actions into the flow. This is a good baseline for every HTTP triggered flow, it's free, it's built in, but it only checks the shape of the request, not who sent it or whether it's genuine, so it's not a substitute for the authentication settings above.

For calling systems that can't authenticate this way (a lot of third party SaaS webhooks fall into this category), the trigger will need to stay on Anyone, and you'll still want to protect it yourself:

* A shared secret passed in the header or query string, checked with a Condition before the flow does anything else.
* Signature validation, if the calling system supports it. A number of SaaS platforms sign their webhook payloads with an HMAC hash of the body using a shared secret, sent in a header (e.g. `X-Hub-Signature-256`). Power Automate doesn't have a native action for this, the usual approach is a small Azure Function that recomputes the hash and returns whether it matches, called from a Condition near the start of the flow, terminating the run if it doesn't. This proves the payload hasn't been tampered with in transit, which authentication alone doesn't cover.
* IP restrictions, where the calling system has known, stable IPs. This isn't a setting on the Power Automate trigger itself, it needs something in front of the flow, such as Azure API Management or Front Door, configured to only forward requests from the allowed IP ranges on to the flow's URL. This is genuinely useful where you want one shared choke point across several flows/APIs, but it's additional Azure infrastructure to build and maintain, not a checkbox on the trigger.

Whichever approach is used, note it in the flow's description, including which authentication mode is set on the trigger and why. If the trigger is intentionally left on Anyone, say so, and explain what's compensating for it (shared secret, signature check etc.), so this doesn't look like an oversight in a future review. If you're using a shared secret, treat it the same as any other credential, rotate it periodically, in line with the guidance on Service Principal secrets above.

| Good Example | Good Reason | Bad Example | Bad Reason |
|--------------|-------------|-------------|------------|
|HTTP trigger set to Specific users in my tenant, listing the calling service principal's object ID, with a defined request body schema| Only the intended caller can trigger the flow, enforced by the platform before the flow runs, and malformed requests are rejected before any actions run| HTTP trigger left on Anyone with no other validation, calling system is a first party Entra ID app that could authenticate| Misses out on built in, platform enforced authentication for no reason|
|HTTP trigger on Anyone (third party webhook, can't send a bearer token), with a signature check against a shared secret in an early Condition, noted in the flow description| A deliberate, documented compensating control for a caller that can't use OAuth, and confirms the payload is genuine| HTTP trigger on Anyone with no validation, relying only on the URL being hard to guess| Anyone who obtains the URL can trigger the flow with any payload|
|Webhook endpoint restricted to known caller IPs via API Management in front of the flow| Requests from outside the expected source are rejected before reaching the flow at all| HTTP trigger URL shared directly, no schema and no way to restrict by caller| No control over who can call it, or what they send|

