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

1. FR-1: Users register with first name, last name, email, and password. Email must be unique.
2. FR-2: Users log in by email and password.
3. FR-3: User profile is created on registration and stores: date of birth, gender, about me, country, and optional profile photo information. 
4. FR-4: User profile is complete only when the country, about me, date of birth, and gender are all set.
5. FR-5: The user cannot add any entry until the profile is complete.
6. FR-6: Country cannot be changed once set.
7. FR-7: Users can update non-country profile fields and profile photo at any time.
8. FR-8: Recipe creation requires: title, instructions, cultural significance, ingredients, techniques, location on the map, and a complete profile.
9. FR-9: The author's profile region is auto-attached as the recipe country.
10. FR-10: The recipe detail page shows: image, title, author, cook time, difficulty, country tags, like button, instructions, cultural significance, ingredients, techniques, and origin-location map. 
11. FR-11: Recipe page shows up to 60 recipes after filtering.
12. FR-12: Ingredient creation requires: name and description.
13. FR-13: Ingredient detail page shows: name, description.
14. FR-14: Techniques creation requires: name, description, cultural significance, and optionally, necessary tools. 
15. FR-15: The author's profile region is auto-attached as the techniques' country.
16. FR-16: The technique detail page shows: name, author, description, cultural significance, and necessary tools.
17. FR-17: Users can like a recipe. 
18. FR-18: The recipe detail page displays a heart button as the total like count.
19. FR-19: Users can comment on any entry (recipe, ingredient, technique). 
20. FR-20: Comments are likeable or dislikeable by any user. 
21. FR-21: Comments are ordered by creation time ascending, replies grouped under their parent.
22. FR-22: Users can search any entry via the search button.
23. FR-23: Recipes — filterable in the Recipe page by: title, author, country, difficulty, cook time min, ingredient name, technique name, instructions keyword, cultural significance keyword.
24. FR-24: Ingredients — filterable in the Ingredient page by: name, author, description. 
25. FR-25: Techniques — filterable in the Technique page by: name, author, country, description keyword, cultural significance keyword, and necessary tools keyword. 
26. FR-26: A "Clear filters" link appears whenever any filter is active.
27. FR-27: The author of an entry can edit it directly.
28. FR-28: Non-authors submit changes on the entries; the system creates a pending proposal.
29. FR-29: The entry author sees inbound proposals on the Proposals page and can approve or reject each with an optional decision note. 
30. FR-30: Approved proposals apply the entries; rejected proposals does nothing.
31. FR-31: Proposers see the status of their own proposals on the same Proposals page.
32. FR-32: Non-authors can report any entry via the Report button with a reason. A new Report is created with a pending status. 
33. FR-33: Staff can reply to the Report.
34. FR-34: Staff can ban a user or delete an entry.
35. FR-35: Culinary Road page has an interactive world map with one marker per recipe. 
36. FR-36: Marker popup shows: recipe image, title, cultural heritage, and a link to details. 
37. FR-37: Culinary Compare page lets users compare ≥2 entries of the same kind. 
38. FR-38: In the Culinary Compare page, tabs switch between Recipes, Ingredients, and Techniques. 
39: FR-39: A multi-select picker lists all entries of the chosen kind, ordered by title; user picks 2+ and submits. 
40. FR-40: With <2 selected, the page shows a "pick at least two" error. 
41. FR-41: After the selection of the comparable objects, a comparison table appears.

## Non-Functional Requirements

1. NFR-1: The system shall return search results within 2 seconds.
2. NFR-2: The system shall support up to 10,000 concurrent users.
3. NFR-3: The system shall replicate all database writes to at least two geographically distinct data centers.
4. NFR-4: All data transmission between client and server shall use TLS 1.2 or higher.
5. NFR-5: The system shall be fully functional on viewport widths from 320px (mobile) to 2560px (large desktop).


