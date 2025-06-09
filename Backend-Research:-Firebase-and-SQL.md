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
