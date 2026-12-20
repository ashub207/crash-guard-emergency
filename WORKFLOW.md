# Crash Guard Emergency Alert - Power Automate Workflow

Crash detection backend: when Crash Guard detects a great impact / slide, it sends an alert, logs it, and notifies by email and Teams. The web app calls 108 directly; this workflow is backend alert/logging.

## Flows
- Crash Guard Emergency Alert (HTTP trigger)
- Crash Guard Emergency Alert - SharePoint Fallback (SharePoint item created)

## Trigger payload
{"name":"Ashish","phone":"","vehicle":"Bike","impactG":4.5,"latitude":0,"longitude":0,"locationUrl":"https://maps.google.com/?q=0,0","timestamp":"2026-12-20T23:30:00+05:30"}
Vehicle: Walk / Bike / Scooter / Car

## Steps
1. When an HTTP request is received
2. Create item in SharePoint CrashAlerts list
3. Send email alert with location link
4. Post Teams message with crash details

## SharePoint
CrashAlerts columns: Title, Phone, Vehicle, ImpactG, Latitude, Longitude, LocationUrl, Timestamp
