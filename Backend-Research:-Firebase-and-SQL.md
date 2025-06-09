# UC Navvy – Backend Research Notes

## Project Goals
Start exploring backend development technologies for UC Navvy:
- SQL
- Firebase
- Hazard storing
- Hazard reporting

---

## Firebase Overview

**Firebase** is a Backend-as-a-Service (BaaS) platform by Google. It offers a full suite of tools to quickly build and scale modern web and mobile apps **without managing your own servers**. Firebase acts as a powerful backend solution, enabling seamless integration of cloud services into React applications. 

### Key Firebase Services:
- **Firestore (Database)** – NoSQL cloud database to store:
  - Hazard reports
  - Building info
  - Routes and user preferences
- **Authentication** – Handles user login (Google login, UC email, etc.)
- **Cloud Functions** – Run custom backend logic like:
  - Hazard alerts
  - "Class starts soon" notifications
- **Hosting** – Deploy and serve the UC Navvy website
- **Storage** – Store large media files (photos/videos of hazards, buildings, maps)
- **Cloud Messaging** *(optional)* – Push notifications (e.g., hazard nearby)

---

## SQL Overview

**SQL (Structured Query Language)** is a standard way to interact with traditional **relational databases**. It's structured, reliable, and great for data with:
- Strict formats
- Relationships (classes → buildings, students → schedules)

Popular cloud-hosted options include:
- **PostgreSQL**
- **MySQL**
- **Google Cloud SQL**

---

##  Firebase vs SQL Summary

###  Firebase vs SQL (Quick Comparison)

| Feature              |  Firebase (Firestore)                         |  SQL (PostgreSQL, Cloud SQL)                          |
|----------------------|-----------------------------------------------|--------------------------------------------------------|
| **Setup**            | Very easy to start                            | Requires schema, server setup                         |
| **Data Type**        | Flexible, document-based (NoSQL)              | Structured, relational (tables)                       |
| **Best For**         | Fast UI features, hazard reports, live data   | Complex data rules, class schedules, structured info  |
| **Real-Time**        | ✅ Built-in real-time sync                     | ❌ Requires polling or triggers                        |
| **Scale**            | Auto-scales                                   | Scales with tuning                                    |
| **UC Navvy Example** | Store hazard reports, map pins                | Store classes, rooms, student data                    |

###   Summary:
Firebase is more flexible and ideal for **live events and user interactions**.  
SQL is better for **structured data** like schedules and relationships.  
>   **Use both together** to combine real-time flexibility with backend power.

---

##   Benefits of Cloud SQL (PostgreSQL) for UC Navvy

| Feature                  | Why It Helps                                                                 |
|--------------------------|------------------------------------------------------------------------------|
| **Fully Managed**        | Google handles backups, scaling, uptime                                      |
| **Firebase Compatible**  | Can connect to Firebase Functions or Node/Express backend                    |
| **Supports GIS (PostGIS)** | Run geo queries like “find hazards near this building”                     |
| **Complex Queries**      | Powerful joins, filters for schedules, users, rooms                          |
| **Security**             | Uses Google IAM for granular access control                                  |
| **Scalable**             | Handles large datasets and user bases                                        |

---

##   Firebase vs SQL vs Both – Comparison Table

| Feature / Use Case                      | 🔥 Firebase (Firestore)                          | 🐘 SQL (Cloud SQL)                            |   Both Together                                                     |
|----------------------------------------|--------------------------------------------------|-----------------------------------------------|---------------------------------------------------------------------|
| **Data Type**                          | NoSQL (flexible, document-based)                | SQL (structured, table-based)                 | Fast unstructured data + deep structured logic                      |
| **Ease of Setup**                      | ✅ Super easy                                    | ❌ Requires setup                             | Use Firebase first, then add SQL as needed                         |
| **Real-Time Updates**                  | ✅ Built-in                                      | ❌ Needs triggers/polling                     | Firebase handles UI updates, SQL runs background tasks             |
| **Data Structure Flexibility**         | ✅ No strict schema                              | ❌ Strict schema                              | Use Firebase for raw data, SQL for validated structure             |
| **Complex Queries (joins, filters)**   | ❌ Limited                                       | ✅ Powerful joins, filtering                  | SQL for analytics, Firebase for quick views                        |
| **Class Schedule Data**               | ⚠️ Doable, but messy                             | ✅ Ideal                                      | Use SQL for structured time/location tables                        |
| **Hazard Reports**                    | ✅ Instantly updatable and shareable             | ❌ Manual update logic                        | Store in Firebase, analyze with SQL                                |
| **Geo / Location Queries**            | ⚠️ Limited (manual calc)                         | ✅ PostGIS plugin                            | Firebase stores pins, SQL runs location math                       |
| **Google Maps Integration**           | ✅ Easy via JSON + Realtime                      | ✅ Geo queries supported                      | Firebase for visuals, SQL for data processing                      |
| **Auth Integration**                  | ✅ Built-in Google, Email                        | ❌ Must implement manually                    | Firebase Auth to secure both databases                             |
| **User Preferences**                  | ✅ Easy to store                                 | ✅ Possible but more complex                  | Firebase for routes, SQL for reports and history                   |
| **Offline Support**                   | ✅ Has offline caching                           | ❌ None                                       | Firebase powers offline UX, SQL resumes sync                       |
| **Scalability**                       | ✅ Auto-scaled infrastructure                    | ✅ Scales with tuning                         | Firebase for bursts, SQL for big structured data                   |
| **Security**                          | ✅ Firebase Rules                                | ✅ SQL IAM + roles                            | App-level control + DB-level logic                                 |
| **Best Use Case**                     | UI features, hazard reports, interactivity       | Structured data, analytics, class management | Both = fast frontend + reliable backend                            |

---

##   Final Summary

Use **Firebase** for:
  - Hazard reports
  - Live map pins
  - User settings and real-time interactions

Use **SQL** for:
  - Storing class times, buildings, and complex relationships
  - Performing analytics or filtering hazards by time/location

-    Use **both** together to get the best of both worlds:
  - Firebase for a **fast, reactive frontend**
  - SQL for a **powerful, structured backend**
---
---
---

### Frontend Development Support – Firebase Google Studio (AI Integration)

To assist with frontend prototyping and rapid development, Firebase Google Studio can be used. It provides an AI-assisted development interface powered by Gemini, allowing us to generate and customize web applications through natural language prompts. This tool is compatible with Firebase backend services and may serve as a useful starting point for building UC Navvy’s frontend interface.

#### Tool Overview

**Firebase Google Studio AI Features:**
- Gemini-based AI interface to scaffold apps using text prompts.
- Start from a blank canvas or import an existing GitHub repository.
- Code editor similar to Visual Studio Code with full backend and frontend access.
- Terminal integration for logging and debugging.
- Auto-generation of API keys when required.
- Built-in GitHub integration for version control.
- Support for public access preview URLs for easy testing.
- Allows selection and modification of specific frontend components.

#### Development Workflow Notes

Steps for AI-driven app creation (based on example video walkthroughs):

1. Use a text prompt to define app structure, components, and UI layout.
2. Request backend setup including Firestore, Authentication, and Storage.
3. Import existing code or link a GitHub repository to continue development.
4. Generate API keys and enable advanced functionality through AI.
5. Use the integrated code editor to view and edit both frontend and backend code.
6. Test the app with a public URL before deployment.
7. Use the integrated GitHub panel to push changes to a repository.

#### Reference Materials

- [Ultimate Beginner’s Guide to Firebase (7 years ago)](https://www.youtube.com/watch?v=9kRgVxULbag)
- [Firebase Tutorial - Full App Walkthrough (2 years ago)](https://www.youtube.com/watch?v=2hR-uWjBAgw)
- [Google Firebase Studio with AI (Gemini-based)](https://www.youtube.com/watch?v=Rd6F5wHIysM)

The last video includes an example of using Gemini to build a pixel Pokémon tracker app, which demonstrates how app logic, storage, and frontend components can be scaffolded using prompts and edited through a full-featured IDE.

#### Application to UC Navvy

Initial testing of an AI-generated navigation prototype was conducted using the following Firebase Studio project:

[https://studio.firebase.google.com/studio-1684619137](https://studio.firebase.google.com/studio-1684619137)

This demonstrates how we can potentially use prompt-driven development for early versions of the UC Navvy interface.

#### Limitations

- AI does not fully integrate backend services; manual setup of Firestore and other components is required.
- Firebase hosting incurs cost (under the Blaze plan).
- AI-generated prototypes require review and refinement before production deployment.
