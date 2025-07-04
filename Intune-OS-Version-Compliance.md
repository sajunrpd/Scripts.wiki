# Script Overview – Intune Device OS Compliance Monthly Report

This PowerShell script connects to Microsoft Graph API using a service principal (client credentials flow) to retrieve all managed devices from Microsoft Intune and generate a device compliance report based on OS version.

Script Location : https://github.com/sajunrpd/Scripts/tree/main/PatchTuesdayComplianceReport


What This Script Does ? 

**Authentication**
Uses your Azure AD app credentials (clientID, clientSecret, tenantID) to obtain an access token from Microsoft Identity Platform.

**Device Inventory Collection**
Calls Microsoft Graph API (/deviceManagement/managedDevices) to fetch all enrolled devices with pagination support.

**Compliance Check**
Compares each device’s OS version against a predefined list of compliant OS versions (Windows 10, Windows 11, macOS, etc.).

**Classification**
Categorizes devices by:

OS Family: Windows 10 / 11 / macOS / Android / Other

Compliance Status: Compliant / Non-Compliant

CSV Report Export
Exports all relevant device info, including last check-in and enrollment date, to a specified CSV file path.

Summary Output
Displays a detailed compliance summary in the console including:

Total device count

Count of compliant vs. non-compliant devices by OS type

What needs to change to your environment ? 

Make sure to regularly update the PowerShell script with the latest relevant OS versions to ensure accurate compliance reporting.

### Define list of compliant OS versions
### ⚠️ NOTE: This list must be updated monthly to include the latest OS versions released via Patch Tuesday updates.
### Add new compliant Windows 10, Windows 11, macOS, and other OS versions as they are approved by your organization or Microsoft.
$compliantVersions = @(
    "10.0.26100.4349","10.0.26100.4351","10.0.26100.4484", # Windows 11 24H2 - June 2025 Patch
    "10.0.22621.5472", "10.0.22631.5472","10.0.22631.5549","10.0.22621.5549", # Windows 11 23H2 - June 2025 Patch
    "10.0.19045.6036", # Windows 10 - June 24 Patch
    "10.0.19044.5965", "10.0.19045.5965", "10.0.19045.5968", # Windows 10 - June 10 Patch
    "15.5.0", "15.5", "14.7.6" # macOS compliant versions
)

## I used the customized CSV output from this script in Power BI to create a detailed and interactive report. It helped me easily monitor OS version compliance across all Intune-managed devices. You can do the same to visualize compliance trends and take proactive actions.

![image](https://github.com/user-attachments/assets/bbd3c1f2-37e4-413d-a111-1c40373f6415)

If you need help, kindly reach our to me on sajunrpd@gmail.com / sajunrp@gmail.com
