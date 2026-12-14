# Canvass Log
### Field Operations & Disaster Recovery Canvassing Application

A browser-based mapping and household canvassing tool designed to support **redacted** field operations during disaster response and recovery.

Developed for door-to-door field teams supporting disaster-affected communities in coordination with the redacted and supporting response partners.

---

## Overview

redacted Canvass Log provides field personnel with a map-based interface for documenting household visits, identifying reported disaster-related needs, recording property damage observations, and organizing follow-up activities.

The application is designed to simplify field documentation, improve situational awareness, and help teams maintain organized canvassing records while operating in affected communities.

## Features

### Interactive Mapping
- Interactive map interface powered by Leaflet.
- Multiple map display options, including streets, satellite, light, and USGS.
- Address search and location lookup.
- GPS-based field location support.
- Map markers for recorded canvassing activity.

### Household Canvassing
- Record attempted household visits.
- Document resident interactions.
- Complete household assessments.
- Record visit history.
- Associate records with team and canvasser information.

### Property Damage Documentation

Available damage classifications:
- Affected
- Minor
- Major
- Destroyed

### Household Needs Identification

Document identified or reported needs, including:
- Water
- Food
- Shelter
- Medical
- Debris
- Mold
- Power
- Roof
- Insurance assistance
- Transportation

### Data Management
- Local browser storage.
- CSV export.
- JSON export and import.
- KML export for compatible mapping applications.
- Household notes and follow-up documentation.

### Responsive Interface
- Desktop and tablet support.
- Mobile-friendly layout.
- Touch-friendly controls.
- Modernized field operations interface.
- Light and dark appearance based on device settings.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Interface styling and responsive layout |
| JavaScript | Application functionality |
| Leaflet | Interactive mapping |
| MapLibre GL JS | Vector map rendering |
| Browser Geolocation API | GPS functionality |
| LocalStorage | Local record persistence |
| ArcGIS Geocoding / Photon | Address search |

The application is designed as a standalone browser-based tool and does not currently require a dedicated application server.

---

## Getting Started

### Option 1: Run Locally

1. Download or clone this repository.
2. Locate the main HTML application file.
3. Open the HTML file in a modern web browser.
4. Allow location access when prompted if GPS functionality is needed.
5. Begin recording canvassing activity.

An internet connection is required for external map resources, map tiles, and address search.

### Option 2: Deploy with GitHub Pages

1. Create a GitHub repository.
2. Upload the application HTML file.
3. Rename the file to `index.html` if necessary.
4. Open repository **Settings**.
5. Select **Pages**.
6. Choose the deployment branch and root directory.
7. Save and wait for deployment.
8. Open the generated GitHub Pages URL.

---

## Data Storage & Security Notice

**Important: This version is a local browser-based prototype.**

Records are stored in the browser's local storage on the device being used.

Current limitations include:

- No centralized database.
- No automatic synchronization between team members.
- No user authentication or role-based access controls.
- No server-side encryption or centralized backup.
- No formal audit logging.
- No guaranteed offline map tile availability.

Address searches may transmit search terms to external geocoding providers.

### Sensitive Information

Do not enter Social Security numbers, financial account information, medical records, or other sensitive personally identifiable information into this version.

Before operational deployment with actual disaster survivors, the application requires an agency-approved data architecture, security review, access controls, retention policy, and authorization from the responsible organization.

---

## Project Status

**Development Stage:** Prototype / Field Testing

The current application provides core canvassing, mapping, household needs documentation, and local export functionality.

Future development opportunities include:

- Centralized database and secure synchronization.
- Individual user accounts and permissions.
- Supervisor dashboard.
- Team and territory management.
- Assignment of canvassing areas.
- Operational reporting and analytics.
- Secure offline data collection and synchronization.
- Improved GIS integration.
- Agency-approved data security and audit capabilities.

---

## Intended Use

This application is intended to support disaster response and recovery field operations by helping canvassing personnel organize household visit information and document community needs.

It is a supplemental field documentation tool and does not replace official FEMA registration, eligibility determinations, damage assessments, agency case-management systems, or other authorized reporting platforms.

---

## Disclaimer

This is an independently developed field operations prototype. It is not an official FEMA or FDEM software product, and publication in this repository does not constitute endorsement, approval, or authorization by FEMA, FDEM, SERT, or any government agency.

All agency names and references are used solely to describe the intended operational context.

---

## License

No open-source license has been assigned unless one is added by the repository owner.

All rights reserved by the project owner until a license is selected and published.

---

**HSST Canvass Log**  
*Supporting organized field documentation, community outreach, and disaster recovery operations.*
