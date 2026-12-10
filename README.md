# Nokia Series 40 Backup Viewer (.nbf)
*Disclaimer: AI was used to write this code.*

This HTML program runs in your browser and allows you to view and export old Nokia Series 40 backup files saved in the .nbf format. This includes text messages (SMS & MMS), emails sent using the default Mail function, phone contacts, phone information and SIM information. 

I have tested this program using a Nokia Asha 210.

# Screenshots

<img width="1280" height="561" alt="Screenshot 2026-12-10 at 08-19-18 Nokia Backup Viewer ( nbf)" src="https://github.com/user-attachments/assets/cbfcceee-8e67-4f08-9f55-1f436f7d63ea" />
<img width="1280" height="561" alt="Screenshot 2026-12-10 at 08-18-08 Nokia Backup Viewer ( nbf)" src="https://github.com/user-attachments/assets/40f56528-cf78-4465-a2a3-9dd96d6383ee" />
<img width="1280" height="561" alt="Screenshot 2026-12-10 at 08-19-10 Nokia Backup Viewer ( nbf)" src="https://github.com/user-attachments/assets/d5640aec-7497-4df5-89cd-639f942b67e7" />

# How to use
To create the backup, navigate to the Settings menu on your phone. Go to "Sync and backup" > "Create backup" > press "Continue" and select the items you wish to backup. Unfortunately I could not implement browser bookmarks in this version since I had none to test with. 

<img width="640" height="480" alt="Photo-1" src="https://github.com/user-attachments/assets/f691b7dd-4c0a-424c-bd7c-d29d5b403458" />
<img width="640" height="480" alt="Photo-2" src="https://github.com/user-attachments/assets/156a623c-4a30-4355-afa6-1c7f5fc50ab6" />
<img width="640" height="480" alt="Photo-3" src="https://github.com/user-attachments/assets/49d8fed0-3517-4410-8f5e-58c2a287c48a" />
<img width="640" height="480" alt="Photo-4(1)" src="https://github.com/user-attachments/assets/bf02f916-9644-428c-8fe6-8f24064f42a8" />

After backing up your device, transfer the file from your microSD card to your PC or other internet-capable device. 

Visit the website linked or download the HTML file from source and import your .nbf file.
This should show you all your data! You can use an example file to test which has been added to the repository.

# Features

**Messaging:**
* SMS Messages
* SMS Delivery reports
* SMS mass texts
* MMS Messages
* MMS Delivery reports
* MMS group chats
* MMS to email
* MMS subjects
* SIM used to send message
* Message drafts
* Archived messages

**Contacts:**
* Contact names
* Contact phone numbers
* Contact e-mail addresses
* Contact labels

**Email:**
* Inbox
* Outbox / Sent mail
* Indication of send failure
* Attachment previews
* Email headers
* Email bodies

**Phone info:**
* Model name
* Theme used
* Voicemail box
* File paths in Settings (ringtones, carrier logos, etc)
* SIM history (ICCID, carrier name, carrier country)

# Issues

Unfortunately some Series 40 phones may fail to back up the data correctly. This has happened to me and has led to data loss.

It is important to not rely on the on-device backup feature and when possible keep data such as SMS messages on the device itself.

One may also create a backup using Nokia Suite which saves it in a different format, .nbu. That may solve any data issues.

Keep in mind Nokia Backup Viewer (.nbf) does not support .nbu files created by Nokia Suite.
