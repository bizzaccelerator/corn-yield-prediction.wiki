# GCP Account & Project Setup

Set up a GCP account with billing enabled and create a dedicated project for your MLOps workloads. 

### Step 1: Create Your Google Account
If you don't already have a Google account, you'll need one first:

Visit Google Account Creation: Go to https://accounts.google.com/signup
Choose Account Type: Select "For personal use" (you can always upgrade later)
Fill Out Information:

Enter your first and last name
Choose a username (this becomes your email: [username@gmail.com](mailto:username@gmail.com))
Create a strong password (use a mix of letters, numbers, symbols)
Confirm your password


Verify Your Identity: Google will ask for a phone number to send a verification code
Complete Setup: Add recovery email (optional but recommended) and accept terms

Pro Tip: Use a dedicated email for professional/cloud work rather than your personal Gmail if you plan to do serious MLOps work.

### Step 2: Sign Up for Google Cloud Platform

Navigate to GCP: Go to https://cloud.google.com/
Click "Get Started for Free": This gives you $300 in free credits for 90 days
Sign In: Use the Google account you just created (or your existing one)
Accept Terms: Read and accept the Google Cloud Platform Terms of Service
Choose Account Type:

Individual: For personal projects or learning
Company: If you're setting this up for business use


Verify Your Identity: You'll need to provide:

Country/region
Phone number for SMS verification
Valid credit/debit card (for identity verification - you won't be charged during free trial)



Important: Even with free credits, Google requires payment info to prevent abuse and verify identity.

### Step 3: Set Up Billing Account

Access Billing: In the GCP Console, go to the hamburger menu (☰) > Billing
Create Billing Account:

Click "Create Account"
Enter billing account name (e.g., "My MLOps Projects")
Confirm your payment method
Set up billing alerts (recommended: 50%, 90%, 100% of budget)


Set Budget Alerts:

Go to Budgets & Alerts
Click "Create Budget"
Set a monthly limit (start with $50-100 for learning projects)
Configure email notifications at 25%, 50%, 75%, and 90%



Why This Matters: Billing accounts control spending across all your projects. Setting budgets prevents unexpected charges while learning.

### Step 4: Create Your Organization (Optional)
For Enterprises or Teams:

Go to Resource Manager: In GCP Console > IAM & Admin > Manage Resources
Create Organization:

You need a Google Workspace or Cloud Identity account
Follow the domain verification process
This provides centralized control over multiple projects



For Individual/Small Projects: Skip this step and work at the project level.

### Step 5: Security Baseline (Critical - Do This Immediately!)

Enable 2-Factor Authentication (2FA)

Go to Google Account Settings: https://myaccount.google.com/security
Click "2-Step Verification": Follow the setup wizard
Add Multiple Methods:

Authenticator app (Google Authenticator, Authy)
Backup phone number
Backup codes (print and store safely)



Set Up Account Recovery

Add Recovery Email: Different from your main account email
Add Recovery Phone: Alternative phone number
Create Security Questions: Choose memorable but not easily guessable answers

Configure GCP-Specific Security

Enable Security Command Center (if using organization):

Go to Security > Security Command Center
Enable the service to monitor security findings


Set Up Cloud Audit Logs:

Go to IAM & Admin > Audit Logs
Enable Admin Read, Data Read, and Data Write for critical services
This tracks who did what in your account


Configure IAM Policies:

Go to IAM & Admin > IAM
Remove unnecessary permissions from default service accounts
Never use primitive roles (Owner, Editor, Viewer) in production


Enable OS Login (for VM access):

Go to Compute Engine > Metadata
Add key: enable-oslogin with value: TRUE
This replaces SSH key management with IAM-based access



Additional Security Measures

Set Up Billing Anomaly Detection:

Go to Billing > Budgets & Alerts
Enable anomaly detection to catch unusual spending patterns


Configure Security Notifications:

Go to IAM & Admin > Settings
Enable email notifications for policy changes


Review Default Settings:

Check that APIs are only enabled when needed
Verify firewall rules are restrictive by default
Ensure Cloud Storage buckets are not publicly accessible



## Common Mistakes to Avoid

Using Personal Email for Business: Create separate accounts for professional use
Skipping 2FA: Your account controls potentially expensive cloud resources
Not Setting Budget Alerts: Cloud costs can escalate quickly while learning
Using Default Service Account Keys: Never download and use default service account JSON keys
Making Resources Public: Always start with private/restricted access and open up only as needed

## What's Next?
After completing these steps, you'll have:

A secure Google Cloud account with proper authentication
Billing set up with budget monitoring
Basic security controls in place
Foundation ready for creating your first MLOps project

The next step would be creating your first project and enabling the specific APIs needed for MLOps work (which we can cover next if you'd like).
Remember: Security isn't a one-time setup. Regularly review your settings, monitor billing alerts, and keep your recovery information updated.Step 1: Create Your Google AccountStep 1: Create Your Google Account
If you don't already have a Google account, you'll need one first:If you don't already have a Google account, you'll need one first:

Visit Google Account Creation: Go to https://accounts.google.com/signupVisit Google Account Creation: Go to https://accounts.google.com/signup
Choose Account Type: Select "For personal use" (you can always upgrade later)Choose Account Type: Select "For personal use" (you can always upgrade later)
Fill Out Information:Fill Out Information:

Enter your first and last nameEnter your first and last name
Choose a username (this becomes your email: [username@gmail.com](mailto:username@gmail.com))Choose a username (this becomes your email: [username@gmail.com](mailto:username@gmail.com))
Create a strong password (use a mix of letters, numbers, symbols)Create a strong password (use a mix of letters, numbers, symbols)
Confirm your passwordConfirm your password


Verify Your Identity: Google will ask for a phone number to send a verification codeVerify Your Identity: Google will ask for a phone number to send a verification code
Complete Setup: Add recovery email (optional but recommended) and accept termsComplete Setup: Add recovery email (optional but recommended) and accept terms

Pro Tip: Use a dedicated email for professional/cloud work rather than your personal Gmail if you plan to do serious MLOps work.Pro Tip: Use a dedicated email for professional/cloud work rather than your personal Gmail if you plan to do serious MLOps work.
Step 2: Sign Up for Google Cloud PlatformStep 2: Sign Up for Google Cloud Platform

Navigate to GCP: Go to https://cloud.google.com/Navigate to GCP: Go to https://cloud.google.com/
Click "Get Started for Free": This gives you $300 in free credits for 90 daysClick "Get Started for Free": This gives you $300 in free credits for 90 days
Sign In: Use the Google account you just created (or your existing one)Sign In: Use the Google account you just created (or your existing one)
Accept Terms: Read and accept the Google Cloud Platform Terms of ServiceAccept Terms: Read and accept the Google Cloud Platform Terms of Service
Choose Account Type:Choose Account Type:

Individual: For personal projects or learningIndividual: For personal projects or learning
Company: If you're setting this up for business useCompany: If you're setting this up for business use


Verify Your Identity: You'll need to provide:Verify Your Identity: You'll need to provide:

Country/regionCountry/region
Phone number for SMS verificationPhone number for SMS verification
Valid credit/debit card (for identity verification - you won't be charged during free trial)Valid credit/debit card (for identity verification - you won't be charged during free trial)



Important: Even with free credits, Google requires payment info to prevent abuse and verify identity.Important: Even with free credits, Google requires payment info to prevent abuse and verify identity.
Step 3: Set Up Billing AccountStep 3: Set Up Billing Account

Access Billing: In the GCP Console, go to the hamburger menu (☰) > BillingAccess Billing: In the GCP Console, go to the hamburger menu (☰) > Billing
Create Billing Account:Create Billing Account:

Click "Create Account"Click "Create Account"
Enter billing account name (e.g., "My MLOps Projects")Enter billing account name (e.g., "My MLOps Projects")
Confirm your payment methodConfirm your payment method
Set up billing alerts (recommended: 50%, 90%, 100% of budget)Set up billing alerts (recommended: 50%, 90%, 100% of budget)


Set Budget Alerts:Set Budget Alerts:

Go to Budgets & AlertsGo to Budgets & Alerts
Click "Create Budget"Click "Create Budget"
Set a monthly limit (start with $50-100 for learning projects)Set a monthly limit (start with $50-100 for learning projects)
Configure email notifications at 25%, 50%, 75%, and 90%Configure email notifications at 25%, 50%, 75%, and 90%



Why This Matters: Billing accounts control spending across all your projects. Setting budgets prevents unexpected charges while learning.Why This Matters: Billing accounts control spending across all your projects. Setting budgets prevents unexpected charges while learning.
Step 4: Create Your Organization (Optional)Step 4: Create Your Organization (Optional)
For Enterprises or Teams:For Enterprises or Teams:

Go to Resource Manager: In GCP Console > IAM & Admin > Manage ResourcesGo to Resource Manager: In GCP Console > IAM & Admin > Manage Resources
Create Organization:Create Organization:

You need a Google Workspace or Cloud Identity accountYou need a Google Workspace or Cloud Identity account
Follow the domain verification processFollow the domain verification process
This provides centralized control over multiple projectsThis provides centralized control over multiple projects



For Individual/Small Projects: Skip this step and work at the project level.For Individual/Small Projects: Skip this step and work at the project level.
Step 5: Security Baseline (Critical - Do This Immediately!)Step 5: Security Baseline (Critical - Do This Immediately!)
Enable 2-Factor Authentication (2FA)Enable 2-Factor Authentication (2FA)

Go to Google Account Settings: https://myaccount.google.com/securityGo to Google Account Settings: https://myaccount.google.com/security
Click "2-Step Verification": Follow the setup wizardClick "2-Step Verification": Follow the setup wizard
Add Multiple Methods:Add Multiple Methods:

Authenticator app (Google Authenticator, Authy)Authenticator app (Google Authenticator, Authy)
Backup phone numberBackup phone number
Backup codes (print and store safely)Backup codes (print and store safely)



Set Up Account RecoverySet Up Account Recovery

Add Recovery Email: Different from your main account emailAdd Recovery Email: Different from your main account email
Add Recovery Phone: Alternative phone numberAdd Recovery Phone: Alternative phone number
Create Security Questions: Choose memorable but not easily guessable answersCreate Security Questions: Choose memorable but not easily guessable answers

Configure GCP-Specific SecurityConfigure GCP-Specific Security

Enable Security Command Center (if using organization):Enable Security Command Center (if using organization):

Go to Security > Security Command CenterGo to Security > Security Command Center
Enable the service to monitor security findingsEnable the service to monitor security findings


Set Up Cloud Audit Logs:Set Up Cloud Audit Logs:

Go to IAM & Admin > Audit LogsGo to IAM & Admin > Audit Logs
Enable Admin Read, Data Read, and Data Write for critical servicesEnable Admin Read, Data Read, and Data Write for critical services
This tracks who did what in your accountThis tracks who did what in your account


Configure IAM Policies:Configure IAM Policies:

Go to IAM & Admin > IAMGo to IAM & Admin > IAM
Remove unnecessary permissions from default service accountsRemove unnecessary permissions from default service accounts
Never use primitive roles (Owner, Editor, Viewer) in productionNever use primitive roles (Owner, Editor, Viewer) in production


Enable OS Login (for VM access):Enable OS Login (for VM access):

Go to Compute Engine > MetadataGo to Compute Engine > Metadata
Add key: enable-oslogin with value: TRUEAdd key: enable-oslogin with value: TRUE
This replaces SSH key management with IAM-based accessThis replaces SSH key management with IAM-based access



Additional Security MeasuresAdditional Security Measures

Set Up Billing Anomaly Detection:Set Up Billing Anomaly Detection:

Go to Billing > Budgets & AlertsGo to Billing > Budgets & Alerts
Enable anomaly detection to catch unusual spending patternsEnable anomaly detection to catch unusual spending patterns


Configure Security Notifications:Configure Security Notifications:

Go to IAM & Admin > SettingsGo to IAM & Admin > Settings
Enable email notifications for policy changesEnable email notifications for policy changes


Review Default Settings:Review Default Settings:

Check that APIs are only enabled when neededCheck that APIs are only enabled when needed
Verify firewall rules are restrictive by defaultVerify firewall rules are restrictive by default
Ensure Cloud Storage buckets are not publicly accessibleEnsure Cloud Storage buckets are not publicly accessible



Common Mistakes to AvoidCommon Mistakes to Avoid

Using Personal Email for Business: Create separate accounts for professional useUsing Personal Email for Business: Create separate accounts for professional use
Skipping 2FA: Your account controls potentially expensive cloud resourcesSkipping 2FA: Your account controls potentially expensive cloud resources
Not Setting Budget Alerts: Cloud costs can escalate quickly while learningNot Setting Budget Alerts: Cloud costs can escalate quickly while learning
Using Default Service Account Keys: Never download and use default service account JSON keysUsing Default Service Account Keys: Never download and use default service account JSON keys
Making Resources Public: Always start with private/restricted access and open up only as neededMaking Resources Public: Always start with private/restricted access and open up only as needed

What's Next?What's Next?
After completing these steps, you'll have:After completing these steps, you'll have:

A secure Google Cloud account with proper authenticationA secure Google Cloud account with proper authentication
Billing set up with budget monitoringBilling set up with budget monitoring
Basic security controls in placeBasic security controls in place
Foundation ready for creating your first MLOps projectFoundation ready for creating your first MLOps project

The next step would be creating your first project and enabling the specific APIs needed for MLOps work (which we can cover next if you'd like).The next step would be creating your first project and enabling the specific APIs needed for MLOps work (which we can cover next if you'd like).
Remember: Security isn't a one-time setup. Regularly review your settings, monitor billing alerts, and keep your recovery information updated.Remember: Security isn't a one-time setup. Regularly review your settings, monitor billing alerts, and keep your recovery information updated.