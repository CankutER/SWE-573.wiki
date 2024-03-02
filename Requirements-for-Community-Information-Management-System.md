## Overview
This wiki page is prepared to document the functional requirements of the Community Information Management System, elicitation work of which has been discussed [in this issue.](https://github.com/CankutER/SWE-573/issues/2). Additionally, this Wiki page has been created to address the task described [in the issue here](https://github.com/CankutER/SWE-573/issues/3), where necessary information to be presented in this Wiki page is given.

## Functional Requirements
* F1: The system shall allow users to create communities.
* F2: The system shall provide builders the mechanism to create information schemas for posts so that the builders can describe the type of information shared in their communities.
* F3: The system shall allow builders to create as many schemas as they need.
* F4: The system shall provide the ability to add data fields schemas, where the key is a chosen title and the value is the data type so that the builders can define the schemas as they please.
* F5: The system shall provide predefined data types for each data field value; such as geolocation, date, text, image, audio, video.
* F6: The system shall have no limit for the amount of data fields defined in a schema.
* F7: The system shall have mechanisms to create, update and delete schemas after a community has been created.
* F8: The system shall enforce users to choose a schema specifically created for the community they interact with before making a post.
* F9: The system shall have "Owner", "Creator", "Moderator" and "User" roles.
* F10: The system shall assign only one "Creator" to each community, which shall be the user who initially creates the community.
* F11: The system shall not allow changing the "Creator" of a community after creation.
* F12: The system shall allow the "Creator" to promote and demote "User"s to "Owner" and from "Owner".
* F13: The system shall not allow an "Owner" to kick or demote another "Owner".
* F14: The system shall allow the "Creator" and an "Owner" to promote/demote demote a "User" to/from "Moderator".
* F15: The system shall allow a "Moderator" to kick a "User".
* F16: The system shall allow a "Moderator" to edit/delete a post of another "User".
* F17: The system shall allow a "User" to report a post.
* F18: The system shall allow a "User" to report a "Moderator".