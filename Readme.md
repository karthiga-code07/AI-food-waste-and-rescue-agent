🍱 AI Food Waste Rescue Agent

An AI-powered food donation and rescue automation system built using n8n that connects food donors with NGOs and organizations in need. The system helps reduce food waste by identifying suitable food donations, matching them with nearby requesters, and automating pickup and delivery coordination.

📌 Project Overview

Food waste is a major problem in restaurants, hostels, and other food establishments, while many people and communities still need food assistance.

The AI Food Waste Rescue Agent provides an automated solution by connecting food donors with NGOs and food requesters through an intelligent matching workflow.

🎯 Objectives

Reduce food waste from restaurants and other food establishments.

Connect food donors with NGOs and organizations.

Automatically match available food with suitable requests.

Check food availability and safety-related conditions.

Automate email notifications.

Coordinate food pickup and delivery confirmation.

⚙️ Technologies Used

n8n – Workflow automation

AI Agent – Intelligent food matching and analysis

Google Sheets – Donor, requester, and matching data management

Google Forms – Food donation, food request, pickup and delivery information collection

Gmail – Automated email notifications

JavaScript – Data processing and matching logic

🔄 Workflow

1. Food Donation Registration

Donors submit food donation details through Google Forms.

2. Food Request Registration

NGOs and other organizations submit their food requirements.

3. Food Matching

The system evaluates donations and requests based on:

Food category

Distance between donor and requester

Expiry / best-before date

Food preparation date

Storage conditions

Available quantity

Food-name similarity is treated as a lower-priority preference.

4. Matching Results

The AI Agent classifies the matching result into three categories:

Suitable: A suitable donation is identified.

Not Suitable: The donation does not meet the matching requirements.

Needs Review: Additional verification is required.

5. Email Notifications

Automated Gmail notifications are sent to donors and requesters based on the matching result.

6. Pickup and Delivery Tracking

Pickup confirmation through Google Forms.

Pickup status updates in Google Sheets.

Delivery confirmation from the requester.

Delivery status and feedback tracking.
