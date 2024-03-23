## Overview
This wiki page is prepared to document the functional requirements of the Community Information Management System, elicitation work of which has been discussed [in this issue.](https://github.com/CankutER/SWE-573/issues/2). Additionally, this Wiki page has been created to address the task described [in the issue here](https://github.com/CankutER/SWE-573/issues/3), where necessary information to be presented in this Wiki page is given.

## Glossary
Guest: Visiter that have not been authenticated.<br>
User: Default role for a visiter that have been authenticated.<br>
Creator: Role assigned for a community to a User who created that community.<br>
Owner: Role assigned by Creator to a User within a community.<br>
Moderator: Role assigned by Creator or Owner to a User within a community.<br>
Post Template/Schema: Prescribed structure for data composed of data fields. Describes the format for information to be shared in a community.

## Functional Requirements
### Community Management
* F1: The system shall allow users to create communities by defining community name, post templates and description.
* F2: The system shall provide builders the mechanism to create information schemas for posts so that the builders can describe the type of information shared in their communities.
* F3: The system shall allow builders to create as many schemas as they need.
* F4: The system shall provide the ability to add data fields to schemas with the option of marking them as required or option, where the key is a chosen title and the value is the data type so that the builders can define the schemas as they please.
* F5: The system shall provide predefined data types for each data field value; such as geolocation, date, text, image, audio, video.
* F6: The system shall have no limit for the amount of data fields defined in a schema.
* F7: The system shall have mechanisms to create, update and delete schemas after a community has been created.
* F8: The system shall enforce users to choose a schema specifically created for the community they interact with before making a post.
### Authorization, Roles and Permisions
* F9: The system shall have "Owner", "Creator", "Moderator" and "User" roles, where "User" is a global default role and overwritten by the other roles inside a community as long as any other role than "User" is given. 
* F10: The system shall assign only one "Creator" to each community, which shall be the user who initially creates the community.
* F11: The system shall not allow changing the "Creator" of a community after creation.
* F12: The system shall allow the "Creator" to promote and demote "User"s to "Owner" and from "Owner".
* F13: The system shall not allow an "Owner" to kick or demote another "Owner".
* F14: The system shall allow the "Creator" and an "Owner" to promote/demote demote a "User" to/from "Moderator".
* F15: The system shall allow a "Moderator" to kick a "User".
* F16: The system shall allow a "Moderator" to edit/delete a post of another "User".
* F17: The system shall allow a "User" to report a post.
* F18: The system shall allow a "User" to report a "Moderator".
### Identity Management
* F19: The system shall provide a profile page for each "User".
* F20: The system shall allow a "User" to have an avatar, description and a username.
* F21: The system shall allow a "User" to create/update/delete all identity information(avatar, description, username, email, password etc.) on the profile page.
* F22: The system shall allow a "User" to see all communities subscribed and roles assigned in those communities as a list on the profile page.
* F23: The system shall allow a "User" to manage community subscriptions (leave community, demote self etc.) on the profile page.
### Security and Interaction
* F24: The system shall not allow direct messaging between "User"s.
* F25: The system shall allow a "User" to view other "User"s' avatar, description and community subscriptions on their profile page.
* F26: The system shall allow a "User" to like or upvote a post.
* F27: The system shall allow a "User" to comment on a post.
* F28: The system shall provide an authentication mechanism.
* F29: The system shall give most liked or upvoted posts priority in terms of order of display in a community's main page.
* F30: The system shall allow a "Creator" and an "Owner" to put tags or labels on the community they are responsible for.
* F31: The system shall be able to recommend communities to a "User" based on the tags of the communities the "User" is already subscribed.
* F32: The system shall allow for to make communities private.
* F33: The system shall only allow "Creator" to make a community private, either at creation or afterwards.
* F34: The system shall allow recruitment of a new "User" to a private community only via invitation.
* F35: The system shall allow any "User" of a private community to send invitation to another "User".
* F36: The system shall provide search mechanisms for finding communities and posts in communities.

## High Level Mocks for "Creator" and "User" Use Cases
![Mocks for High Level Use Cases](https://github.com/CankutER/SWE-573/blob/main/Deliverables/swe_573_req_mocks.drawio.png)


