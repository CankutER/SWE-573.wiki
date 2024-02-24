## Overview of the Problem
Considering the tasks stated in this [issue](https://github.com/CankutER/SWE-573/issues/2), it is needed to have an understanding of Community Information Management Systems(CIS). Customer has described the system as a platform where users can create communities where they are able to define the information schema that is to be used in that certain community they create. Also, users are able to join these communities and contribute. As emphasized by the customer, main goal of the system is not to have a fixed approach to define communities in a certain way but to provide mechanisms to the user to allow them to create communities with structures of their choice.
## Possible Solution Approaches
Approaches mentioned below are ones that have been inferred based on intuition and some research. Explaining these approaches, it is expected to have a better base for requirement questions and possibly give the customer a "A-ha, this one is the one I want!" moment. For all the text below, "builders" will refer to the users that create communities, "users" will refer to the regular users that are part of a community. It is worth noting that solution 2 is inspired from [this paper](https://pages.cs.wisc.edu/~anhai/papers/ieee-deb06-cimple.pdf).
### Solution 1: Data Provided by the User, Hard Schema
In this solution, community platform will depend on the data that the users will provide during its lifecycle. Meaning that, as users share information, platform will index those and grow a structured data pool. In order to structure the data and make indexing easier, builders will define how information sharing should be. They will define the schema for a post, including what fields to exist, data/media format for these fields and possibly which fields can be optional and which ones are required. 
### Solution 2: Data Provided by The Builder, Soft Schema
In this solution, builders will provide the sources for data feed while creating a community. System will check the data feeds in certain intervals and create a semi-structured data based off of these. The reason for the processed data being semi-structured is that since the raw data will be acquired from different resources it is impossible to expect them in similar formats and bend them into a certain schema. However, an attempt to make it somewhat structured may be creating entities and relations out of the raw data and possibly record them in a relational database to allow users to query for keywords or entities/relations. Nonetheless, this solution seems to be much more advanced and significantly more challenging compared to the first solution.

## Requirement Elicitation Questions:
### Common Questions for Both Solutions:

* Should system allow users to like/dislike/rank/vote the posts of other users?
* Should system support a filtering system based on the user interactions defined in the previous question?
* Should system offer a user's page specific to each user? If so, which features should be included in user's page? (create posts, save posts from other users, keep user profile info etc.)
* Should the system put a limit on the number of communities that can be created by a builder?
* Can users or builders create sub-communities?
* If users are able to create sub-communities, should they get the consent of the builder of the parent community?
* Should sub-communities inherit the data pool of the parent community?
* Can builders make their communities public/private? If so, what should be the flow to accept a new user to a private community; through application or through invitation?

### For Solution 1:

* Which media types the system should support for builders to choose from while defining the schema? (urls, geolocations, text, images etc.)
* Should system have a certain limit for the amount of fields in schemas defined by the builders?
* Should system allow users to make posts that do not comply with the schema and provide different subpages for schema and non-schema posts?

### For Solution 2:

* What kind of sources the system should accept as the data feed? (URLs, API keys, URIs for file system connections like sftp etc.)
* What should be other inputs received by the builder to create a structure out of the raw data? (Entities, Relations, keywords to look for in the data feed, any cues to help structuring the raw data etc.)
* In which form the system should present the processed data to users? (Example: System can create posts in a certain format on the community page as it continues to process data from the feed, like a blog or a news website)


