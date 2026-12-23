---
layout: default
title: Privacy policy
permalink: /privacy/
---

# Privacy policy

<p class="meta">Last updated {{ site.policy_updated }}</p>

{{ site.app_name }} is made by an independent developer ("we"). The app has no accounts, no advertising, no analytics and no third-party tracking code, and we don't run servers of our own. It stores your household's records in Apple's iCloud using CloudKit. We don't collect any personal data. This page explains what that means in practice.

## The short version

- Your pets, medications, dose history, seizure log, videos and vet contacts are stored in **your household's iCloud** (the account of whoever set up the household) and shared only with the people they invite. We can't see them.
- When someone logs a dose, the app saves a small **encrypted** dose notice in the app's shared iCloud area so the rest of your household gets a notification. Only your household's phones can read it, and it's deleted within about an hour.
- Calendar access is optional. Your events never leave your phone. Only "busy at a dose time" is shared with your household.
- We don't sell data, share it with advertisers, or use it to track you.

## Data stored in your iCloud

When you set up a household, the app creates a private iCloud space in the account of the person who set it up (the "owner") and shares it with the people they invite, using Apple's iCloud sharing. It holds:

- Pets: name, species, photo, rescue plan and vet visit dates.
- Medications and schedules: name, strength, dose times, supply and refill dates.
- The dose log: which dose was given or skipped, when, and by whom (the name each person enters).
- Seizure records, if you turn the seizure log on: start time, duration, notes, who logged it, and any video clip and thumbnail.
- Vet contacts you add: name, phone number and address.
- Each person's name in the household, their alarm settings, and the dose times they are busy at (see Calendar below).

Only the owner and invited members can read this data. It is protected by Apple's iCloud security, and it counts toward the owner's iCloud storage. We (the developer) have no access to it. Apple's handling of iCloud data is covered by [Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

A copy is also kept on each member's iPhone so the app works offline.

## Dose notices

iOS can only send a notification to every household member, even when the app is closed, if the dose is posted to an area of iCloud that belongs to the app rather than to the owner. So each time someone logs a dose, the app also saves a small dose notice in the app's public CloudKit database.

The notice is encrypted on the phone with a secret that only your household's phones have. It's kept in your household's iCloud data, never anywhere we can read. The name, medication, amount, status and time inside it can only be read by your household's phones. We can't read them, and neither can anyone else. The code it's filed under is also made from that secret, so it reveals nothing about your household. When someone is removed from the household, the app makes a new secret once everyone else's phone has caught up.

The notification first arrives saying only "Dose logged". Your phone then decrypts the notice and shows who gave which dose. If it can't, for example just after a restart before you've unlocked it, you still get the notification with the shorter text.

Each phone deletes the notices it created about an hour after sending them. While a notice exists, Apple's iCloud records which iCloud account created it, as it does for any iCloud data. That record is in a form specific to this app, which tells us nothing about who you are. Settings › Notifications also has a "test" button that posts the same kind of notice.

In the few seconds after someone joins, before their phone has the secret, their phone gets a notice that says only "Someone logged a dose", with no name, medication or time. If someone in your household still has a version of the app from before encryption (only possible for early testers), notices are also sent readable to that person's phone until they update.

## Calendar

If you allow it, the app reads your calendars on your iPhone each day to check whether you have an event at an upcoming dose time, and shows a morning reminder if you do. Event titles, places, attendees and notes are never stored or shared. If "Share when I'm busy" is on, the app shares only the dose times you're busy at with your household, through your shared iCloud data, so they know to cover for you. You can exclude individual calendars, turn off sharing, or turn the morning heads-up off in the app's calendar settings, and you can revoke access at any time in iOS Settings.

## Camera, microphone and Photos

The camera and microphone are used only when you choose to film a seizure. You can also pick an existing video from your photo library; iOS shows its own picker, and the app receives only the video you choose, not access to your library. Videos are stored with the seizure record in your household's iCloud as described above.

## Notifications and alarms

Alarms and reminders are scheduled on your iPhone with Apple's AlarmKit and notification services. Notifications between phones are delivered by Apple's push notification service.

## Sharing you choose

If you export a vet report or share a video, it goes wherever you send it (for example email or AirDrop). The invite link you send to household members gives them access to your household's data until the owner removes them with Settings › Manage who has access.

## What we don't do

- No accounts and no sign-in beyond the iCloud account already on your iPhone.
- No analytics, advertising or tracking SDKs, and no data sold or shared with third parties.
- We don't collect any personal data: everything the app stores is in your own iCloud or encrypted so that only your household can read it.
- No location, contacts or health data from Apple Health is read.

Apple may give us anonymous crash reports and usage statistics if you have chosen to share them with app developers in iOS Settings. That is controlled by Apple and by you.

## Keeping and deleting your data

Your household's data stays in the owner's iCloud until it is deleted. Deleting a pet or a seizure record in the app deletes it for everyone in the household. Deleting the app from a phone removes the copy on that phone but not the iCloud data. To remove the iCloud data, the owner can delete the app's data in iOS Settings › [your name] › iCloud › Manage Storage. Signing out of iCloud clears the household data from that phone. Dose notices are deleted automatically about an hour after they're sent.

## Children

The app is not directed at children under 13, and we don't knowingly collect information from them.

## Changes

If this policy changes, we'll update this page and the date at the top. Significant changes will also be noted in the app's release notes.

## Contact

Questions or requests about privacy: [{{ site.contact_email }}](mailto:{{ site.contact_email }}).
