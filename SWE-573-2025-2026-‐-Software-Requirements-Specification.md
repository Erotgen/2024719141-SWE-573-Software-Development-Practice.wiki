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
3. FR-3: The region where the user will share information must be selected from a predefined list of options that includes all provinces in the world.
4. FR-4: The selected information sharing region should not be changed again.
5. FR-5: The system should not allow a new recipe with the same name to be created for the same region.
6. FR-6: To prevent the spread of misinformation and other inappropriate behavior, there should be a report page where users can report recipes.
7. FR-7: Posts that receive 100 complaints should be deleted.
8. FR-8: If 10 posts by the same person are deleted, their account should be locked for one month. If another 10 posts are deleted after that, their account should be permanently closed.
9. FR-9: Users should only be able to enter recipes for the provinces where they are located. They should not be able to enter recipes for any other location outside their own province.
10. FR-10: Changes made by users to recipes must be approved by people in the same region. Changes that receive 100 approvals should be added to the recipe.
11. FR-11: To make recipes and the techniques easy to find, a tag system should be used next to the search button. Recipes and techniques with those tags should be visible.
12. FR-12: Everyone should be able to enter information into tags, and the approval rules above should also apply here.
13. FR-13: An interactive world map should be available for users who want to search by region, and recipes for the selected region should appear on this map.
14. FR-14: To enable data interpretation, the web application should support graph creation. Users should be able to create bar and pie charts with the data they want.
15. FR-15: User-based searches should be possible, and when a user's profile is accessed, information about which recipes they have contributed to and their location should be available.

## Non-Functional Requirements

1. NFR-1: The system shall return search results within 2 seconds.NFR-2: The system shall support up to 10,000 concurrent users.
2. NFR-3: The system shall replicate all database writes to at least two geographically distinct data centers.
3. NFR-4: All data transmission between client and server shall use TLS 1.2 or higher.
4. NFR-5: The system shall be fully functional on viewport widths from 320px (mobile) to 2560px (large desktop).

## Class Diagram

<img width="1124" height="1164" alt="image" src="https://github.com/user-attachments/assets/ac4b7148-1d21-4724-b6d1-84b5a281ef03" />

This class diagram was created on the online.visual-paradigm.com website.


