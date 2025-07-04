# Script Overview – Intune Device OS (Patch Tuesday) Compliance Monthly Report

As Intune Admins, we often struggle to keep track of whether devices are truly up to date with the latest monthly OS patches. So I built a PowerShell script that connects to Microsoft Graph, pulls all enrolled devices, checks their OS versions against a list of approved builds, and neatly exports the results into a custom CSV file.
I then plugged that data into Power BI to generate an interactive compliance dashboard — making it super easy to track:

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

## What needs to change to your environment ? 

Make sure to regularly update the PowerShell script with the latest relevant OS versions to ensure accurate compliance reporting.

### Define list of compliant OS versions
⚠️ **NOTE:** This list must be updated monthly to include the latest OS versions released via Patch Tuesday updates.

Add new compliant Windows 10, Windows 11, macOS, and other OS versions as they are approved by your organization or Microsoft.

![image](https://github.com/user-attachments/assets/ed7d351e-4647-4f70-9c45-ab81e1cb3bc1)

**_I used the customized CSV output from this script in Power BI to create a detailed and interactive report. It helped me easily monitor OS version compliance across all Intune-managed devices. You can do the same to visualize compliance trends and take proactive actions._**

![image](https://github.com/user-attachments/assets/44d79229-b771-44e8-a9e6-600970ca488d)

If you need help, kindly reach out to me on sajunrpd@gmail.com / sajunrp@gmail.com
