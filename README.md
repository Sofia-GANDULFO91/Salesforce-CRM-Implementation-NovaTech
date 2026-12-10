

# Salesforce CRM Implementation – NovaTech Solutions

## Project Overview

NovaTech Solutions is a hands-on Salesforce CRM implementation project for a fictional technology company.

The project focuses on configuring Salesforce to improve customer relationship management, sales processes, customer service operations, and business automation.

It demonstrates practical Salesforce Administration skills through configuration, data modeling, automation, testing, and technical documentation.

## Business Requirements

- Manage customer accounts and contacts.
- Track sales opportunities and commercial activities.
- Manage customer service cases.
- Classify customers using custom fields.
- Automate follow-up activities.
- Improve business process efficiency.
- Build reports and dashboards.

## Implemented Features

### 1. Sales Cloud – CRM Configuration

- Created and configured Accounts.
- Created Contacts and linked them to Accounts.
- Created Opportunities associated with customer Accounts.
- Configured customer information and relationships.

### 2. Service Cloud – Case Management

- Created and managed customer service Cases.
- Linked Cases to Accounts and Contacts.
- Verified record relationships.

### 3. Salesforce Customization

- Created a custom Picklist field: `Segmento_de_cliente`.
- Configured the following values:
  - Small Business
  - Medium Business
  - Large Business
- Configured Field-Level Security.
- Added the custom field to the Account page layout.
- Tested field functionality.

### 4. Process Automation – Flow Builder

Created an active Record-Triggered Flow:

**Flow Name:** Create Automatic Task When a Case Is Created

**Trigger:** When a Case record is created.

**Automation:**
- Automatically creates a follow-up Task.
- Sets the Task Subject to "Seguimiento de nuevo caso".
- Sets Status to Not Started.
- Sets Priority to Normal.
- Links the Task to the Case that triggered the Flow.
- Automatically assigns the Task to the Case Owner using the Case Owner ID.
- Successfully tested automatic Task creation and assignment to the Case Owner.
- 
### 5. Reports & Dashboards

Created two Salesforce Reports:

**1. NovaTech - Opportunity Pipeline**
- Displays opportunities by sales stage.
- Includes Account Name, Opportunity Name, Stage, Amount and Close Date.
- Includes a chart grouped by Stage.

**2. NovaTech - Case Management**
- Displays customer support cases by status.
- Includes Case Number, Subject, Account Name, Contact Name, Status, Priority and Case Origin.
- Includes a chart grouped by Status.

**Dashboard:** NovaTech - CRM Performance Dashboard

- Combines both reports into a single visual dashboard.
- Provides an overview of sales opportunities and customer support cases.
- Successfully created and saved in Salesforce.

**Testing:** Successfully tested the automation by creating a new Case and verifying that Salesforce generated the related follow-up Task.

### 6. User Management & Security

Configured user access and permissions in Salesforce.

**Created User: Martin Lopez**
- User License: Salesforce
- Profile: Standard User
- Role: Sales Representative
- Status: Active

**Role Hierarchy**
- Created the Sales Representative role under CEO.
- Assigned the role to Martin Lopez.

**Permission Set Assignment**
- Assigned Salesforce Console User to Martin Lopez.
- Verified the successful assignment.

**Security Concepts Practiced**
- User Management
- Profiles and Roles
- Role Hierarchy
- Permission Sets
- User Access Configuration
  
- ### 7. Security & Access Management

Configured Salesforce Organization-Wide Defaults (OWD) to strengthen record-level security.

**Organization-Wide Defaults:**

| Object | Default Internal Access | Default External Access |
|---|---|---|
| Accounts | Private | Private |
| Contacts | Controlled by Parent | Controlled by Parent |
| Opportunities | Private | Private |
| Cases | Private | Private |

### Sharing Rules & Public Groups

**Account Sharing Rule**
- Created `NovaTech - Sales Account Sharing`.
- Rule Type: Based on Record Owner.
- Records owned by: Sales Representative.
- Shared with: CEO.
- Account Access: Read Only.

**Public Group**
- Created `NovaTech Sales Team`.
- Added Martin Lopez as a group member.
- Configured the group for centralized access management.

- ### Field-Level Security (FLS)

Configured field-level access for the custom Account field `Segmento_de_cliente`.

**Standard User Profile:**
- Field Visibility: Enabled.
- Read Only: Disabled.
- Users with the Standard User profile can view and edit the field, subject to record-level access.

- ### Custom Permission Set

Created a custom Permission Set: `NovaTech Sales Access`.

**Object Permissions:**

| Object | Read | Create | Edit | Delete |
|---|---|---|---|---|
| Accounts | Yes | Yes | Yes | No |
| Opportunities | Yes | Yes | Yes | No |
| Cases | Yes | Yes | Yes | No |

- View All: Disabled.
- Modify All: Disabled.
- Assigned the Permission Set to Martin Lopez.
- Successfully verified the assignment.

**Key Concepts Practiced:**
- Custom Permission Sets
- Object-Level Security
- User Access Management
- Least Privilege Principle

**Key Concepts Practiced:**
- Field-Level Security (FLS)
- Profile-Based Field Permissions
- Field Visibility
- Read and Edit Access

**Key Concepts Practiced:**
- Sharing Rules
- Public Groups
- Record-Level Access
- Role-Based Sharing
- Access Management

**Security Configuration:**
- Updated Accounts internal access from Public Read/Write to Private.
- Reviewed record-level access for Accounts, Contacts, Opportunities and Cases.
- Verified the OWD configuration after saving.
- Reviewed the role hierarchy and its impact on record access.

**Key Concepts Practiced:**
- Organization-Wide Defaults (OWD)
- Record-Level Security
- Private Sharing Model
- Controlled by Parent
- Role Hierarchy and Record Access

## Salesforce Skills

- Salesforce Administration
- Sales Cloud
- Service Cloud
- Data Modeling
- Standard and Custom Objects
- Custom Fields and Picklists
- Field-Level Security
- Page Layout Configuration
- Record-Triggered Flows
- Create Records Automation
- CRM Data Relationships
- Functional Testing and Documentation

  ### Security Configuration Review & Validation

A security review was performed to verify the configuration of user access and record-level security in the NovaTech Salesforce environment.

**User Access Verification**

Test user: `Martin Lopez`

- Profile: `Standard User`.
- Permission Sets assigned:
  - `NovaTech Sales Access`
  - `Salesforce Console User`
- Public Group Membership: `NovaTech Sales Team`.
- User status: Active.

**Organization-Wide Defaults (OWD) Verification**

| Object | Internal Access |
|---|---|
| Accounts | Private |
| Opportunities | Private |
| Cases | Private |
| Contacts | Controlled by Parent |

**Role Hierarchy Verification**

- CEO
  - Sales Representative

Verified that the role hierarchy allows access to subordinate records when Grant Access Using Hierarchies is enabled.

**Sharing Rules Verification**

- Rule: `NovaTech - Sales Account Sharing`.
- Based on: Record Owner.
- Shared with: CEO.
- Access Level: Read Only.

**Field-Level Security Verification**

Custom field: `Segmento de cliente`

- Standard User: Visible enabled.
- Read Only disabled.
- Field visibility and editability verified in the Account record.

**Validation Results**

The following configurations were reviewed and verified through Salesforce Setup:

- User profile and Permission Set assignments.
- Object-level permissions.
- Organization-Wide Defaults.
- Role hierarchy.
- Account sharing rules.
- Field-Level Security.

Note: An interactive login test using the Martin Lopez account was not completed. Validation was limited to the user's configuration and permission assignments in Setup.

**Key Concepts Practiced:**
- Salesforce Security Model.
- User Access Management.
- Object-Level Security.
- Record-Level Security.
- Field-Level Security.
- Security Configuration Review.

## Planned Enhancements

The project will continue expanding with:

- Advanced Flow Builder automation.
- Reports and Dashboards.
- User Management and Security.
- Salesforce Data Cloud / Data 360.
- Agentforce configuration and use cases.
- Additional testing and technical documentation.

## Project Status

**In Progress**

Core CRM configuration and the first automated business process have been implemented and tested successfully.

## Author

Salesforce CRM & Administration Learning Portfolio


