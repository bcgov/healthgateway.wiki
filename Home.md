**Notice: Release Notes are now located in the [Health Gateway application](https://www.healthgateway.gov.bc.ca/release-notes)**. 

# Health Gateway Release Notes
**September 10, 2020 - v1.2.6 - Menu Enhancements, MSP and Immunization Records**
- We implemented minor enhancements to the menu buttons and mobile menu. 
- This sprint included integration work with Immunization and Medical Service Plan billing systems. Data is now displayed in the Health Gateway development environment and final testing and validation will take place prior to production launch. 
**August 27, 2020 - v1.2.5.3 - Fixed Title for COVID Lab Result, Mobile Menu Close**
- This was a minor fix to the COVID-19 Lab Result timeline entry, to show a more descriptive title, rather than the type of test administered. 
- The mobile menu was updated to show an "X" to close the menu. 
**August 26, 2020 - v1.2.5 - COVID-19 Test Results, Calendar Enhancements, Application Star Rating, Health Insights**
- To support the COVID-19 response, the Health Gateway will now provide access to COVID-19 test results for BC residents. This feature includes a notification via SMS/Email that the COVID-19 result is available. 
- We enhanced the date picker for the calendar to be easier to use. 
- Upon logout, users will now be asked to provide a star rating. 
- We implemented the first iteration for our Health Insights page to support users in understanding patterns in their health care. 

**August 13, 2020 - v1.2.4.2 - Hotfix to add Google Verification for Search Console** 

**August 12, 2020 - v1.2.4 - Landing Page, Troubleshooting, Analytics**
- The landing page was updated to provide some clarity around available data in the Health Gateway and goals to be realized through future features

**July 29, 2020 - v1.2.3 - Calendar Navigation, Email Communications, Decommission HNClient**
- We implemented features that now allow users to navigate within the calendar month view by adding a date picker. Note that only months and years with health records can be selected, enabling faster discovery of health records. Also, when a user toggles between month and list view, the date context remains. That is, a user can flip back and forth between the two views while staying on the same relative date range. 
- The Health Gateway team can now send communication emails to users. 
- The remaining code for HNClient, an application used for the previous dispensed medication integration has now been removed. Any associated technical debt is no longer affecting Health Gateway. 

**July 15, 2020 - v1.2.2 - Navigation, Usability and Token Storage**
- As the Health Gateway could potentially display numerous records for users, we improved the navigation from the month calendar. You can now click on the icon on a specific date and be taken to the list view for details. 
- The sidebar menu has been updated to show sub-menu items to minimize clutter and only show buttons in the context of the page they are relevant to (Timeline and Profile). 
- The "Notes" feature of the site will show a popover with a brief description of what the feature can be used for. 
- The loading spinner was enhanced to convey to the user that records are being fetched. 
- Finally, token storage was enhanced to allow for larger access tokens in cookie storage. 

**July 6, 2020 - v1.2.1.1 - Fixed Protective Word**
- We implemented a fix to allow user to enter protective word correctly. 

**July 3, 2020 - v1.2.1 - Banner Posts, UI Improvements**
- We implemented a feature which will allow us to post banner messages to be displayed on the landing page, such as important updates. 
- Improvements to the user interface include updates to the timeline cards and renaming the "Notes" filter to "My Notes" for clarity. 

**June 26, 2020 - v1.2.0.2 - Fixed Brand Name Look-up**
- This hot-fix implemented improvements to the medication query, to address lengthy loading times and occasional timeouts. 

**June 23, 2020 - v1.2.0.1 - Enhanced Logging**
- We improved our logs to assist with debugging.  

**May 4, 2020 - v1.1.8.1 - Launched Enhanced Medications**
- **Full History of Medications** - Users of the Health Gateway can now see the full history of medications in the PharmaNet system, as far back as 1996. Due to system limitations, the Health Gateway returns up to 20,000 dispensed medication records. 

**April 29, 2020 - v1.1.8 - Security, Communications and Profile Menu**
- **Security** - To close out our final sprint for Release 1.1, the Health Gateway team ensured compliance with government security standards as we transition to our enhanced medication service. 
- **Communications** - We added a communication module for Health Gateway administrators, enabling the ability to add scheduled banner posts to the landing page. 
- **Profile Menu** - To maintain consistency for users using the menu, we added links to the menu for users who are on the profile page. 

**April 22, 2020 - v1.1.7.1 - Implemented fix for pagination error**
- Fixed error associated with pagination counts which was resulting in issues with loading of the application. 

**April 15, 2020 - v1.1.7 - User Interface Enhancements, User Support**
- **User Interface Enhancements** - As new functionality is continually developed, the application menu was revamped to allow for easy navigation, with features accessible from the menu. We also added a pagination feature for those with large numbers of records. 
- **User Support** - To better support our users, we added an email management feature which will allow the Health Gateway team to resend emails, such as Beta Invites for wait listed users. The feedback form has been updated to allow users to provide feedback and have their questions answered. When messages are sent through this contact form, the Health Gateway team will be able to respond via email. 

**March 31, 2020 - v1.1.6 - Enhanced Medication Service, Filters and Printing** 
- **Enhanced Medications** - We have end to end functionality on our new medication service, with the same look and feel, but for most users, the list of dispensed medications will be more comprehensive than the current 14 month view. This feature will be finalized and deployed in the next sprint or two. 
- **New Feature: Timeline Filters** - We built filters for the health care timeline which allow you to filter between Medications and Notes and any future data sets. 
- **Printing** - User feedback suggested that a print function would support consultations, as patients often have bring notes on paper to review with their care providers during their appointments. This is the first iteration of the print feature and produces printout of what is displayed on the timeline. Users can select filters and then print as needed. 

**March 17, 2020 - v1.1.5 - Patient Notes, Enhanced Medication Progress, Admin Dashboard Stats**
- **New Feature: Patient Notes** - Based on early feedback and interviews, users expressed a common desire to be able to add their own notes. In this sprint, we are releasing the first iteration of Patient Notes, a simple free text entry into the Health Care Timeline. Users can add, edit and delete notes and if they close their accounts, the notes are deleted from the application. 
- **Enhanced Medications** - We did further development to enable viewing of the full medication history, currently limited to 14 months. We expect this enhanced medication list to be available in a coming sprint. 
- **Admin Dashboard Stats** - As more British Columbians register and start using the Health Gateway, we want to monitor the stats so we can best support the growing number of users. 

**March 3, 2020 - v1.1.4 - Account Management**
- **Terms of Service**: We added a feature which will notify users via email when the Terms of Service has been updated. Users who are logging in for the first time since the Terms of Service have been updated will see a banner notifying them of the update when they login. 
- **Account Closure**: We added a feature which allows users to close their Health Gateway account from the profile page. If a user clicks on the "Close My Account" link, their account will be deactivated for 30 days, during which they can recover the account. After 30 days has elapsed, the user's account and personally entered information (once note feature is implemented) will be removed permanently. 
- This release also includes minor fixes for the Administration Module of the Health Gateway. 

We plan on developing a Patient Notes feature next, allowing users to add their own relevant health information. An updated Terms of Service will be released when the Patient Notes feature is ready. As mentioned above, Patient Notes will be deleted if a user chooses to close their account. 

**February 19, 2020 - v1.1.3 - Immunization and Administration**
- Initial work on providing Immunization data
- Administration module to manage client feedback
- Administration module fixes

**February 5, 2020 - v1.1.2.5 - Fixed Beta User Registration**
- Fixed registration error for beta users 

**February 4, 2020 - v1.1.2.4 - Queuing and Inviting More Users, Education Links and Info, Administration**
- Users will receive a confirmation email after joining the beta wait list
- Email removal feature is now more prominent in the user profile 
- HealthLink card directs users to HealthLink BC and 811 Service
- Administration module created to provide access to job scheduler and manage the wait list

**January 23, 2020 - v1.1.2.1 - Fixed Drug Loader Programs**
- Implemented fixes for federal and provincial drug loader programs 
 
**January 21, 2020 – v1.1.1 – Filter, User Profile, Beta User Queuing**
- Added search filter to allow users to search for specific medications and prescribing physicians 
- Added user profile, where users can see their name and change/remove their email
- Deployed beta user queuing, enabling those interested in joining as early users to authenticate with the BC Services Card and add their email to the wait list 

**January 13, 2020 – v1.1.0 – Minor fixes, enhancements and infrastructure upgrade** 
- Added authentication error warning and redirect
- Added Health Gateway to Google Search Console for analytics 
- Upgraded build agents to .NET 3.1 from .NET 2.1

**December 10, 2019 - v1.0.1 – Minor fix**
- Email not verified bug fixed to disappear after email has been verified 

**December 6, 2019 - v1.0 – Health Gateway Launch**
- Launched minimum viable product, providing group of patient partners with access to their medication dispense history over the last 14 months. 
- BC Services Card used for sign-on, meeting the standard for Level 3 Identity Assurance (In-person/Virtual Identity Proofing and 2-Factor Authentication). 

Learn more about the BC Developers Exchange
[![Watch the video](https://img.youtube.com/vi/4HnY7oIvnTI/0.jpg)](http://www.youtube.com/watch?v=4HnY7oIvnTI)
