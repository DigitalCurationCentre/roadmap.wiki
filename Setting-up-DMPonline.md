### Index

* [Accessing administrator functions](https://github.com/DigitalCurationCentre/roadmap/wiki/Setting-up-DMPonline#accessing-administrator-functions)
* [Granting administrator privileges](https://github.com/DigitalCurationCentre/roadmap/wiki/Setting-up-DMPonline#granting-administrator-privileges)
* [Customising your institutional profile](https://github.com/DigitalCurationCentre/roadmap/wiki/Setting-up-DMPonline#customising-your-institutional-profile)
* [Providing feedback on plans](https://github.com/DigitalCurationCentre/roadmap/wiki/Setting-up-DMPonline#providing-feedback-on-plans)

-------------------
# Accessing administrator functions

If you would like to customise DMPonline, please [contact the DCC](mailto:dmponline@dcc.ac.uk) to request administrator access. Once you have admin privileges, you will see an additional menu as shown below. This has several items:

* **Plans** provides access to all institutional Data Management Plans. You can view individual plans and download metadata on them all.
* **Templates** allows you to create your own templates and customise funder templates
* **Guidance** allows you to create themed guidance to apply across all templates in the tool
* **Organisational details** allows you to edit your profile by adding logos and links, and enable the DMP feedback / review option
* **Users** allows you to see details for all users in your organisation
* **Usage** provides statistics on the number of users and plans created per month by users in your organisation

![Admin access](https://user-images.githubusercontent.com/47178106/143576187-61b75810-4d58-451a-92c1-842ffc9457fa.jpg)

-----------------------

# Granting administrator privileges
Select "Users" from the Admin features dropdown menu. You will see a list of all users affiliated with your institution/organisation. Click the "Edit" link in the "Edit privileges" column and check the appropriate boxes.

![Edit privileges](https://user-images.githubusercontent.com/47178106/108093015-2d64d700-7075-11eb-9f16-9504e4544682.png)

You will see a list of 6 privileges that you can grant individually, or you can check the top-level box to grant all privileges at once. Uncheck the boxes and click Save to remove privileges.

* Manage user privileges: assign privileges to others in your organisation; you can only assign the privileges you have yourself
* Manage templates: create new organisational templates, edit existing ones, and customise funder templates
* Manage guidance: create and edit guidance
* Manage organisation details: edit organisational details (name, URLs, contact email, logo)
* Use API: provides you with an API token and grants rights to harvest info from the tool
* Review plans: allow your colleagues to provide feedback on the plans through the comment section 

--------------------------
# Customising your institutional profile
Select "Organisation details" from the Admin features dropdown menu. You will see that there are three tabs you can edit: 

* Profile information
* Request feedback 
* School/Departments

![Org details 3 tabs](https://user-images.githubusercontent.com/47178106/143576454-fc61f5ec-6259-4d1a-8a1f-5e6aa1fd0914.png)

## **Profile information**
This is where the name of your organisation is. A contact email address is required. This will be used to alert you to requests for feedback on plans from users at your institution/organisation, if the feature is enabled.
You can also add up to five organisations URLs that will appear at the top bar. You can also add here the Google tracker.

## **Request feedback**
By default this is off, but you can allow your users to access feedback through the tool by switching it on. You can use the sample message or type any information you wish the researchers to be notified about when they hit request feedback. More information about providing feedback on plans is below. 
![Request Feedback](https://user-images.githubusercontent.com/47178106/143577367-99f338a9-1e6d-4c3f-8001-a11ccd5b5985.png)

## **School/Departments**
If you want to collect more information about your users, you can add school or department in this tab and users will be able to go through their profile and add this in their profiles. You can see individual school/departments when you go through the admin>users> and either download all the users or just sort by school/department if you want to look at them within the tool. 
![School/Departments](https://user-images.githubusercontent.com/47178106/143577617-0ad81be8-02ac-483b-821d-12e2d2a61801.png)

-------------------

### Providing feedback on plans
The "Organisation details" page contains a second tab: "Request feedback." This is where you can enable the functionality for users at your organisation to request feedback on their plans. If enabled, users will see a button to "Request feedback" on the Share tab while writing their plan. 

When they click the button they will receive an automated email notification (provided by an administrator in the Subject and Message fields below). This message will also display on-screen. We suggest that you include details about who will respond to the request and on what timeline. Also note that the sample message below contains special values for the user name %{user_name} and plan name %{plan_name}. If you include these in the message they will automatically populate with the appropriate user name and plan name for each request.

![Request feedback](https://github.com/DigitalCurationCentre/roadmap/blob/master/doc/plan-feedback.png)

The administrator contact email will also receive an email notification that a plan has been submitted for feedback. Submitted plans will appear in a Notifications panel on the "Plans" page. From here administrators can click to open the plan in read-only mode and provide comments in the right-hand panel beside each question. When finished commenting, return to the Plans page and click the link to "Complete" your feedback. This will trigger another email notification to the plan owner that you are finished providing feedback on their plan.

![Plans](https://github.com/DigitalCurationCentre/roadmap/blob/master/doc/plans.PNG)