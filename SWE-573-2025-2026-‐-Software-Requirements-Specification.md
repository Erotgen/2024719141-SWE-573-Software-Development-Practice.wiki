# Software Requirements Specification

## Objective

The purpose of this document is to eliminate any confusion that may arise while developing this project and to ensure that all stakeholders are on the same page.

## Scope

CulinaryGraph is a platform where users can share everything related to food in their region, including recipes, techniques, history, etc. Users can share food-related information specific to their regions on this platform, analyze data, or compare world cuisines.

## Target Audience

* Home Cooks
* Culinary Students
* Food Researchers
* Recipe Developers

## Functional Requirements

1. FR-1: The system shall allow users to register using an email address and password, as well as Google accounts.
2. FR-2: When registering, users must provide their first name, last name, date of birth, email address, profile photo, a description about themselves, and select the region where they will share information.
3. FR-3: The system should check whether this region exists.
4. FR-4: The selected information sharing region should not be changed again.
5. FR-5: The system should not allow a new recipe with the same name to be created for the same region.
6. FR-6: To prevent the spread of misinformation and other inappropriate behavior, there should be a report page where users can report recipes.
7. FR-7: Reported posts and users are flagged for the admins.
8. FR-8: Administrators can ban reported users and delete reported posts.
9. FR-9: The system ensures that posts made by users appear only in their own regions.
10. FR-10: Administrators can lock pages containing disputed content.
11. FR-11: An interactive world map should be available for users who want to search by region, and recipes for the selected region should appear on this map.
12. FR-12: To enable data interpretation, the web application should support graph creation. Users should be able to create bar and pie charts with the data they want.
13. FR-13: User-based searches should be possible, and when a user's profile is accessed, information about which recipes they have contributed to and their location should be available.

## Non-Functional Requirements

1. NFR-1: The system shall return search results within 2 seconds.NFR-2: The system shall support up to 10,000 concurrent users.
2. NFR-3: The system shall replicate all database writes to at least two geographically distinct data centers.
3. NFR-4: All data transmission between client and server shall use TLS 1.2 or higher.
4. NFR-5: The system shall be fully functional on viewport widths from 320px (mobile) to 2560px (large desktop).

## Class Diagram

<img width="1124" height="1164" alt="image" src="https://github.com/user-attachments/assets/ac4b7148-1d21-4724-b6d1-84b5a281ef03" />

This class diagram was created on the online.visual-paradigm.com website.


