# Software Requirements Specification

## Functional Requirements

1. FR-1: The system shall allow users to register using an email address and password, as well as Google accounts.
2. FR-2: The system should verify the region where the user is located when they create an account using location services and should not allow the user to select a location.
3. FR-3: The system should not allow a new recipe with the same name to be created for the same region.
4. FR-4: To prevent the spread of misinformation and other inappropriate behavior, there should be a report page where users can report recipes. Recipes reported here should be forwarded to administrators for review.
5. FR-5: Users should only be able to enter recipes for the provinces where they are located. They should not be able to enter recipes for any other location outside their own province.
6. FR-6: Changes made by users to recipes must be approved by people in the same region. Changes that receive 100 approvals should be added to the recipe.
7. FR-7: To make recipes and the techniques used in them easy to find, a tag system should be used next to the search button. Recipes and techniques with those tags should be visible.
8. FR-8: An interactive world map should be available for users who want to search by region, and recipes for the selected region should appear on this map.
9. FR-9: To enable data interpretation, the web application should support graph creation. Users should be able to create bar and pie charts with the data they want.
10. FR-10: User-based searches should be possible, and when a user's profile is accessed, information about which recipes they have contributed to and their location should be available.

## Non-Functional Requirements
1. NFR-1: The system shall return search results within 2 seconds.NFR-2: The system shall support up to 10,000 concurrent users.
2. NFR-3: The system shall replicate all database writes to at least two geographically distinct data centers.
3. NFR-4: All data transmission between client and server shall use TLS 1.2 or higher.
4. NFR-5: The system shall be fully functional on viewport widths from 320px (mobile) to 2560px (large desktop).