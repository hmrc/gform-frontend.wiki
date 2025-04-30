**Step 1: Log in to Agents External Stubs**

* Open your browser and navigate to the Agents External Stubs page:https://test-www.tax.service.gov.uk/agents-external-stubs/
* On the landing page, create a new agent login by selecting the "Sign in" option(user ID=test123 and planet=“HMRC”.
* Set the Principal Enrolment to:
* Enrolment Type: HMRC-AS-AGENT
* Ensure Credential Strength is set to Strong.
* Click Submit to create the agent login

**Step 2: Find a Test User with a VRN**

* On the Agents External Stubs page, locate and click on the "Test Users" section.
* Browse through the list of test users and identify one that has a VRN (VAT Registration Number). 
For ex. look in the section Services and check for the "HMRC-MTD-VAT (038254769)"
* Copy the VRN (038254769) for later use.

**Step 3: Assign Delegated Enrolment to Agent**

* Switch back to your agent user by clicking on “Show Current User” at the top of the page.
* Add Delegated Enrolment for the VRN:
* Click "EDIT" and navigate to the section "Delegated enrolments assigned to this user"
* Enrolment Type: HMRC-MTD-VAT
* Identifier: VRN
* Value: <the_vrn_number> (paste the VRN copied from the test user)
* Click Submit to save the changes.
* 📌 Note: When adding the VRN to the agent, it should automatically be added to the group as well. Verify that the VRN appears in both the agent and the group. You will find the information in "View Group details" section and "Principal enrolments assigned to this user"


**Step 4: Authenticate as the Agent in Auth Login Stub**
* Open a new browser tab and go to the Auth Login Stub page: https://test-www.tax.service.gov.uk/auth-login-stub/gg-sign-in? 
  continue=/submissions/new-form/???
* Populate the required fields using the agent details you just created:
* Credential ID: (Use the User ID of the agent you created)
* Affinity Group: Agent
* Group ID: (Copy the Group ID from the agent profile)
* Agent Code: (This can be found in the Group details)
* Session ID: (Retrieve from the agent session)
* Click Submit to complete the authentication.
* 📌 Note: Do not continue with the form and complete the STEP 5 first. 


**Step 5: Refresh and Re-add Delegated Enrolment**
* Switch back to the Agents External Services page.
* Refresh the agent page:
* This will remove the delegated enrolment from the agent, but it will still exist at the group level.
* Copy the VRN from the group.
* Re-add the delegated enrolment to the agent:
* Enrolment Type: HMRC-MTD-VAT
* Identifier: VRN
* Value: (Paste the copied VRN)
* Click Submit to reassign the delegated enrolment.

**Step 6: Test the Setup**
* Switch back to the form in the Auth Login Stub tab.
* Refresh the page.
* Your setup should now be complete, and the form submission should work as expected.