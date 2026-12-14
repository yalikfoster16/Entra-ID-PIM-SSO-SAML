# Entra-ID-PIM-SSO-SAML
This project demonstrates privileged access management and single sign-on in a Microsoft Entra ID tenant for the fictional Foster Technologies. Building on Labs 1 through 3, it covers eligible role assignments with Privileged Identity Management, MFA-protected role activation, audit history, and single sign-on to an enterprise application using a SAML trust, applying least-privilege and centralized authentication.

---

### Tools and Technology

- Microsoft Entra ID (cloud-native tenant)
- Microsoft Entra Admin Center
- Microsoft Entra Privileged Identity Management (PIM)
- Microsoft Entra ID Roles and Administrators
- Microsoft Authenticator (MFA)
- Microsoft Entra Enterprise Applications
- Microsoft Entra SAML Toolkit
- SAML Signing Certificate
- Microsoft My Apps Portal
- Microsoft Entra Sign-in Logs

---

### Part 1: Eligible Role Assignment

Standing admin access means a user holds powerful permissions all day, even when they are not using them. An eligible assignment gives a user the ability to request a role only when needed, which reduces the risk if the account is ever compromised.

1: In the Entra ID dropdown select ID Governance then Privileged Identity Management

2: Select Microsoft Entra Roles then Roles

3: Select Security Reader then press Add Assignments

4: Select Bruce Wayne then press Next

5: Set the Assignment Type to Eligible then press Assign

<img width="1892" height="982" alt="1-eligible-assignment" src="https://github.com/user-attachments/assets/4935e514-4274-45d3-afe3-23c550f5dd1f" />


---

### Part 2: Role Activation Settings

PIM settings control what a user must do to activate a role. Requiring MFA and a written reason adds a second layer of verification and creates a record of why access was needed.

1: In Privileged Identity Management select Settings then Security Reader then Edit

2: Configure the following settings:

- Maximum Activation Duration: 1 hour
- On Activation Require: Azure MFA
- Require Justification on Activation: Yes

3: Press Update

<img width="1895" height="982" alt="2-role-settings" src="https://github.com/user-attachments/assets/37265c65-9b09-40c9-9b80-3fd0d5c8dc0c" />


---

### Part 3: Role Activation

Activation turns an eligible assignment into an active one for a limited time. When the time expires, the permissions are removed automatically.

1: In a private browser window sign in to the Entra Admin Center as Bruce Wayne

2: Go to Privileged Identity Management then My Roles then Eligible Assignments

3: Select Activate next to Security Reader

4: Complete the MFA prompt

5: Enter a justification then press Activate

<img width="1898" height="906" alt="3-activation-request" src="https://github.com/user-attachments/assets/1d50f833-2e4b-4cbb-b23b-e2f12a2f6ae8" />


6: Select the Active Assignments tab and confirm Security Reader appears with an end time

<img width="1911" height="901" alt="4 active-assignment" src="https://github.com/user-attachments/assets/940bb24b-eb64-414c-ba0a-1cde5cbd6194" />


---

### Part 4: Audit History

PIM records every activation, including who activated the role, when, and the reason given. This history supports security reviews and compliance.

1: In Privileged Identity Management select Microsoft Entra Roles then Resource Audit

2: Locate Bruce Wayne's activation entry and confirm the justification and time are recorded

<img width="602" height="895" alt="5-audit-history" src="https://github.com/user-attachments/assets/21879a1d-1769-4ed5-9e57-7c4de2ea6f60" />


### Part 5: Enterprise Application and User Access

Enterprise applications let Entra ID act as the central sign-in service for other apps. A non-gallery application is a custom app registered in the tenant, which is how SAML is set up for apps that are not in the Microsoft gallery. Only users or groups assigned to an application can sign in to it, which keeps access limited to the people who need it.

1: In the Entra ID dropdown select Enterprise Apps then New Application

2: Select Create Your Own Application

3: Enter the following information then press Create:

- Name: Foster-SAML-Test-App
- Option: Integrate any other application you don't find in the gallery (Non-gallery)

<img width="1907" height="908" alt="6-add-application" src="https://github.com/user-attachments/assets/b153cba7-3207-42e7-a07a-a555fab2269c" />


4: Open the application then select Users and Groups

5: Press Add User/Group then select Bruce Wayne

6: Press Select then Assign

<img width="1897" height="905" alt="7-user-assigned" src="https://github.com/user-attachments/assets/c95ba1cc-4290-45a7-b01d-c11091add54f" />


---

### Part 6: Configure SAML in Entra ID

SAML is the language Entra ID (the identity provider) and the application (the service provider) use to trust each other. The metadata file contains the details and signing certificate the application needs to confirm that sign-in messages really came from Entra ID.

1: In the application select Single Sign-On then SAML

2: Select the pencil icon on Basic SAML Configuration

3: Enter the Identifier (Entity ID) and Reply URL (ACS URL) shown on the test application's instructions page at https://sptest.iamshowcase.com/ then press Save

4: In the SAML Certificates section download Federation Metadata XML

<img width="1901" height="902" alt="8-basic-saml-config" src="https://github.com/user-attachments/assets/528c841f-cb4d-4bb3-a788-e81c4ad6f716" />


---

### Part 7: Configure the Application Side

The trust must be set up on both sides. The application needs the Entra ID metadata file so it knows who to trust.

1: Go to https://sptest.iamshowcase.com/ then select Instructions

2: Select SP Initiated SSO

3: Select Choose File, upload the downloaded Federation Metadata XML, and submit it

<img width="1906" height="960" alt="9-app-saml-settings" src="https://github.com/user-attachments/assets/96e6cd36-4eda-4174-99df-666cf083804e" />


---

### Part 8: Test Single Sign-On

A successful test shows the user signing in through Entra ID and the application receiving the SAML response.

1: In the Entra ID application select Single Sign-On then press Test This Application

2: Sign in as Bruce Wayne and confirm the SAML response is received by the application

<img width="1893" height="1017" alt="10-successful-sso" src="https://github.com/user-attachments/assets/d218306b-cab7-4922-b7c7-2a54706f11de" />

---

### Part 9: Verify in Sign-in Logs

Sign-in logs confirm which application was accessed, how the user authenticated, and which policies applied.

1: In the Entra ID dropdown select Monitoring & Health then Sign-in Logs

2: Filter by the application name and select Bruce Wayne's sign-in

3: Review the Basic Info and Conditional Access tabs

<img width="1910" height="491" alt="11 sign in logs to see if it was successful" src="https://github.com/user-attachments/assets/854746d6-33bd-403e-9e5c-d21dfa4458dd" />

---

### Key Takeaways

- **Least privilege:** Privileged Identity Management replaces standing admin access with eligible roles that must be activated when needed, which shrinks the window an attacker can use a compromised admin account.
- **Just-in-time access:** Role activation is time-limited, so permissions expire automatically after the maximum activation duration.
- **Accountability:** Requiring MFA and a written justification for activation, plus PIM's audit history, records who used elevated access, when, and why.
- **Centralized authentication:** Single sign-on lets users authenticate once with Entra ID and access applications without managing a separate password for each one.
- **SAML trust:** SAML works because both sides are configured to trust each other. Entra ID (the identity provider) signs the sign-in message, and the application (the service provider) verifies it using the metadata and certificate.
- **Access control:** Only users and groups assigned to an enterprise application can sign in to it.
- **Verification:** Sign-in logs confirm the application, the user, the result, and which policies applied, which supports troubleshooting and auditing.

---

### What I Learned

- How to assign a role as eligible instead of active, and why this is safer than permanent admin access.
- How to configure PIM activation rules, including a maximum duration, MFA on activation, and required justification.
- How to activate a role as a user, and how to find the activation in the PIM audit history.
- The difference between an identity provider and a service provider, and how SAML connects them.
- How to create a non-gallery enterprise application and configure SAML single sign-on with an Identifier (Entity ID) and Reply URL.
- That the Reply URL must match exactly, because a mismatch causes sign-in errors.
- How to exchange the Federation Metadata XML so the application trusts Entra ID.
- How to test SSO and confirm a successful sign-in in both the application and the Entra ID sign-in logs.
- How to troubleshoot when a tutorial's sample app stopped working: I found the cause, switched to a supported test application, and adjusted the configuration to match.
