# Electric Sunshine Cult - Music Release Automation System

## Complete Implementation Tutorial

This tutorial guides you through setting up the Google Apps Script automation system for your music release workflow. The system transforms your current manual process into an efficient pipeline that handles everything from artist submissions through post-release marketing, all without requiring external tools like Make.com.

---

## 1. System Overview

### What This System Does

The Google Apps Script automation connects your existing infrastructure—Wix Forms submissions, Google Sheets tracking, and Google Drive folder organization—into a unified workflow. When you mark a submission as approved in your spreadsheet, the system automatically creates the complete folder structure, generates AI-powered marketing content for all platforms, and sends notifications to your Discord channel.

The automation handles the following tasks without manual intervention: creates standardized folder structures for each release in your Google Drive, generates SoundCloud descriptions, YouTube descriptions, social media captions, and Vizzy.io instructions using OpenAI AI, sends Discord notifications at every workflow milestone, creates distribution-ready CSV metadata for Symphonic, and generates post-release marketing content when releases go live.

### Prerequisites

Before beginning the setup process, ensure you have the following: access to your Google Sheets document ("Submission Form Releases"), access to your Google Drive folder ("Track Submissions" with ID: 120tM90lfHYKjiTfnBIf9Xjy4s0BLDzYU), a Discord server with webhook creation permissions, an OpenAI API key (free to create at platform.openai.com), and a Google account with edit access to both the Sheets and Drive.

---

## 2. Google Sheets Preparation

### Adding Required Columns

Your current Google Sheets contains 71 columns capturing comprehensive submission data. You need to add several columns to support the automation workflow. These columns track the progress of each submission through your release pipeline.

Open your Google Sheets document and add the following columns to row 1, starting at column AV (position 22, after your existing data):

| Column Letter | Header Name | Purpose |
|--------------|-------------|---------|
| AV | Status | Current workflow stage |
| AW | Google Drive Link | Link to release folder |
| AX | Pre-Save Link | Hypeedit campaign URL |
| AY | SoundCloud Link | Published track URL |
| AZ | YouTube Link | Visualizer video URL |
| BA | A&R Notes | Internal comments |

To add these columns, right-click on column AV (or whichever column is first empty), select "Insert 1 right," and type the header name. Repeat for each required column.

### Setting Up Status Validation

To ensure consistency in status entries, create a dropdown menu for the Status column. Click on column AV (the Status column header), then go to Data > Data validation. In the validation criteria, select "List from a range" and enter the following values, each separated by a comma:

```
Pending Review, Track Accepted, Visualizer In Progress, Visualizer Ready, Promo Ready, Symphonic Upload Ready, Distribution Confirmed, Pre-Save Live, Released, Post-Release Active, Rejected
```

Alternatively, select "List of items" and enter the same values. Enable "Show dropdown list in cell" and "Reject input" for data integrity. Click Save.

### Status Workflow Reference

Understanding the status flow helps you know when to update each submission. The Pending Review status indicates a new submission awaiting your A&R team evaluation. When you approve a submission, change the status to Track Accepted, which triggers the automation to create folders and generate AI content. Visualizer In Progress shows that Vizzy.io creation is underway, while Visualizer Ready indicates completion and readiness for distribution.

Promo Ready means artwork and promotional materials are prepared. Symphonic Upload Ready appears when distribution CSV is generated. Distribution Confirmed confirms successful upload to Symphonic. Pre-Save Live shows the Hypeedit campaign is active. Released indicates the release is live on all platforms, triggering post-release content generation. Finally, Post-Release Active tracks ongoing marketing efforts.

---

## 3. Google Apps Script Setup

### Opening the Script Editor

With your Google Sheets open, click Extensions in the menu bar, then select Apps Script. This opens a new browser tab with the Google Apps Script editor. If this is your first time opening Apps Script, you may see a welcome screen; click "Blank Project" to continue.

The Apps Script editor consists of three main areas: the left sidebar showing your project files (currently showing Code.gs), the central code editor where you write and edit scripts, and the top toolbar with save, run, and debug buttons.

### Creating the Script File

The script file has been created for you. You need to copy its contents into the Apps Script editor. Open the file called "ESC_Music_Release_Automation.gs" that was provided, select all the code (Ctrl+A or Cmd+A), copy it (Ctrl+C or Cmd+C), then paste it into the Apps Script editor, replacing any existing code.

Once pasted, click the floppy disk icon or press Ctrl+S to save. The script will automatically be named "Code.gs" unless you rename it in the project settings.

### Configuring the Script

The script contains a CONFIG section at the top that requires your specific values. Scroll to the top of the script and locate the CONFIG object. You need to update several values to match your setup:

The DRIVE_FOLDER_ID should already be set to "120tM90lfHYKjiTfnBIf9Xjy4s0BLDzuyu" for your Track Submissions folder. Verify the SHEET_NAME matches your spreadsheet tab name (likely "External"). Confirm the column letters match where you added your new columns (AV for Status, AW for Google Drive Link, etc.).

The DISCORD_WEBHOOK_URL requires your specific Discord webhook URL. If you don't have one, see the Discord Configuration section below. The OPENAI_API_KEY requires your personal API key from OpenAI. If you don't have one, see the OpenAI Setup section below.

After making changes, save the script (Ctrl+S or Cmd+S).

### Discord Webhook Setup

To receive Discord notifications, you need to create a webhook in your Discord server. Open Discord in your browser or desktop app and navigate to your server. Click the server name in the top-left corner, then select Server Settings from the dropdown menu. In the left sidebar, click Integrations, then click the Webhooks button. Click "Create Webhook" to create a new webhook.

Give your webhook a name like "ESC Release Bot" and select the channel where you want notifications to appear. Copy the webhook URL that appears. Return to the Apps Script editor and paste this URL into the CONFIG object where indicated. Save the script.

### OpenAI API Setup

To generate AI-powered marketing content, you need an OpenAI API key. Visit platform.openai.com and sign in or create an account. Click your profile icon in the top-right corner and select "API Keys" from the menu. Click "Create new secret key" and give it a name (like "ESC Automation"). Copy the generated key immediately; it will not be shown again.

Return to the Apps Script editor and paste this key into the CONFIG object as the OPENAI_API_KEY value. Save the script.

Note that OpenAI provides free credits for new accounts, but usage beyond that incurs charges. Monitor your usage at platform.openai.com/account/usage to avoid unexpected costs.

---

## 4. Running and Testing the System

### Initial Setup Run

Before enabling automatic triggers, test the system manually to verify everything works. In the Apps Script editor toolbar, locate the function dropdown (showing "getDashboardStats" by default). Click it and select "setupTriggers" from the list. Click the Run button (the play icon) to execute the function.

You may see a permissions dialog requesting access to your Google account. Click "Review Permissions" and select your account. You may see a warning that the app isn't verified; click "Advanced" and then "Go to (unsafe)" to continue (this is safe because you wrote the script yourself). Click "Allow" to grant the necessary permissions.

The function will create hourly triggers and display a confirmation dialog in your spreadsheet. Click OK to dismiss it.

### Testing Individual Functions

After the initial setup, test individual components to verify they work correctly. Return to your Google Sheets document and refresh the page. You should see a new menu called "ESC Automation" in the menu bar.

Click ESC Automation > Test Discord to verify your Discord integration is working. Check your Discord channel for a test message. If you don't receive a message, verify your webhook URL is correct in the script.

Click ESC Automation > View Dashboard to see current statistics on your releases. This confirms the script can read your spreadsheet data.

### Testing Folder Creation

To test the folder creation feature, select any row in your spreadsheet that contains an artist submission (not the header row). Click ESC Automation > Create Release Folder. The script will create the folder structure in your Google Drive and update the Google Drive Link column with the folder URL.

Check your Google Drive to verify the folder was created with all eight subfolders inside.

### Testing AI Content Generation

After creating a folder, test the AI content generation. With the same row selected (or select a new one), click ESC Automation > Generate AI Content. The script will call OpenAI and generate marketing content for all platforms.

Check the Google Drive folder you just created. Inside, navigate to the "07_Social_Descriptions" folder. You should see five new text files containing the generated content.

---

## 5. Understanding the Automation Flow

### How the Automation Works

The system operates on a trigger-based model. The main function called "onStatusChange" runs automatically every hour (thanks to the trigger you set up). This function scans your Google Sheets for submissions with specific status values and performs corresponding actions.

When you change a submission's status to "Track Accepted," the automation detects this change on its next hourly check. It creates the folder structure in Google Drive, generates AI marketing content, and sends a Discord notification. Similarly, when you change a status to "Released," the automation generates post-release marketing content and sends a release announcement.

### Automatic vs. Manual Actions

The automation handles several tasks automatically: checking for status changes every hour, creating folder structures when submissions are approved, generating AI content when submissions are approved, generating post-release content when releases go live, and sending Discord notifications for key milestones.

However, some tasks still require manual intervention: uploading audio files to Google Drive, uploading artwork to Google Drive, creating visualizers in Vizzy.io and downloading them, uploading releases to Symphonic distribution, creating pre-save campaigns in Hypeedit, uploading tracks to SoundCloud and YouTube, and updating status values in the spreadsheet.

This hybrid approach ensures you maintain quality control over creative elements while automating repetitive administrative tasks.

---

## 6. Using the System Daily

### Processing New Submissions

When new submissions arrive through your Wix Forms, they appear in your Google Sheets with "Pending Review" status (or empty if you haven't added the Status column yet). Your A&R team reviews these submissions using your existing process.

To approve a submission for release, change the Status column to "Track Accepted." On the next hourly automation run (or immediately if you click "Run Status Check" from the menu), the system creates the folder structure and generates content.

### Monitoring Progress

Use the ESC Automation > View Dashboard menu option to see how many submissions are at each status level. This gives you a quick overview of your release pipeline.

Alternatively, filter your spreadsheet by the Status column to see all submissions at a particular stage.

### Handling Issues

If the automation encounters errors, check the Apps Script logs. In the Apps Script editor, click the clock icon (Executions) in the left sidebar to see recent execution history. Failed executions show error messages that help diagnose issues.

Common issues include: invalid API keys (verify your OpenAI and Discord credentials), missing folders (ensure the Drive folder ID is correct), and permission errors (re-run the permissions setup).

---

## 7. Advanced Features

### Partner Releases

For partner releases requiring additional folders, use the createAdditionalFolder function. This can be called manually or extended in the script to automatically create folders like "09_Partner_Contracts" or "10_Legal" when processing specific submission types.

### Customizing AI Prompts

The AI prompts in the generateMarketingContent function can be customized to better match your brand voice. Locate the prompt strings in the script and modify them to change the tone, length, or focus of generated content.

For example, to generate more Instagram-focused content, modify the socialPrompt to emphasize visual platforms and hashtags.

### Adding New Statuses

To add new workflow stages, update both the STATUS object in the script and the validation list in your Google Sheets. For example, if you want to add a "Mastering" stage between acceptance and visualizer, add it to both locations.

### Scheduling Release Day Actions

The automation currently generates post-release content when you set the status to "Released." For more precise control, you can modify the script to trigger specific actions at scheduled times. However, the current manual-status approach provides more flexibility for most release workflows.

---

## 8. Troubleshooting Guide

### Script Won't Run

If you see errors when running the script, check the following: ensure you're logged into the correct Google account that has access to both the Sheets and Drive, verify all required libraries are included (the script uses only built-in Apps Script services), and check for syntax errors in the code (look for red underlines in the editor).

### Permissions Errors

If you receive permission errors, you need to re-authorize the script. In the Apps Script editor, click the clock icon, find a recent execution, and click "Reauthorize." Follow the prompts to grant permissions again.

### Discord Notifications Not Working

Verify your Discord webhook URL is correct and hasn't expired. Test with the "Test Discord" menu option. If still not working, check that your Discord server allows webhooks (some servers disable them).

### AI Content Generation Failing

If AI content generation fails, the most common cause is an invalid or expired API key. Verify your OpenAI key is correct and that you have API credits remaining. Check platform.openai.com/account/usage to see your current balance.

### Folders Not Creating

If folders aren't being created, verify the DRIVE_FOLDER_ID points to an existing folder you have access to. The folder must exist and be accessible to your account.

---

## 9. Maintenance and Updates

### Monitoring Usage

Regularly check your OpenAI usage at platform.openai.com/account/usage to avoid running out of credits. The cost per generated content is minimal (fractions of a cent), but it's good practice to monitor.

### Updating the Script

As your workflow evolves, you may need to modify the script. Any changes you make in the Apps Script editor persist until you overwrite them. Keep a backup of your modified script by copying it to a local file.

### Disabling Automation

If you need to temporarily disable the automation, click ESC Automation > Run Status Check and note the function name, or go to the Apps Script editor, click the clock icon, and manually delete the triggers. Use "removeTriggers" function to quickly disable all automation.

---

## 10. Quick Reference

### Menu Commands

The ESC Automation menu provides quick access to all system functions: Create Release Folder generates the folder structure for the selected submission, Generate AI Content creates marketing copy for the selected submission, View Dashboard shows statistics on release statuses, Test Discord sends a test notification, Run Status Check manually triggers the status check (normally runs hourly), and Configure Settings opens the settings dialog.

### Status Values

Use these exact status values (case-sensitive) in your spreadsheet: Pending Review, Track Accepted, Visualizer In Progress, Visualizer Ready, Promo Ready, Symphonic Upload Ready, Distribution Confirmed, Pre-Save Live, Released, Post-Release Active, Rejected.

### Folder Structure

Each release folder contains: 01_Track_Masters (audio files), 02_Artwork (cover art), 03_Music_Visualizer (Vizzy.io videos), 04_Promo_Materials (marketing graphics), 05_Distribution (Symphonic files), 06_Pre-Save (Hypeedit links), 07_Social_Descriptions (AI-generated copy), and 08_Post-Release (final content).

---

This tutorial provides everything you need to set up and use the Electric Sunshine Cult Music Release Automation System. The combination of Google Apps Script with your existing infrastructure creates a powerful, free automation solution that scales with your label's growth.

---

**Document Version:** 1.0  
**Created:** March 2026  
**Author:** MiniMax Agent  
**For:** Electric Sunshine Cult
