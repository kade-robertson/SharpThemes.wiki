There are two main objects related to badges in **SharpThemes**:
 - `BadgeGroup`
 - `Badge`

All of these objects have an overloaded `ToString()` function which returns their data in the standard JSON formatting they are retrieved in.

A **BadgeGroup** object contains the following fields:

 - `Count (uint)`: The number of results found for a particular search.
 - `Badges (List<Badge>)`: A list of the badges found from the search, ordered as specified.
 - `UserPriveledge`: The privilege level of the user making the request. For now this will always be null.

A **Badge** object contains the following fields:

 - `ID (uint)`: The ID associated with the badge.
 - `Name (string)`: The name of the badge.
 - `Description (string)`: The provided description of the badge.
 - `CreatedBy (string)`: The user who created the badge.
 - `Downloads (uint)`: The number of people who have downloaded the badge.
 - `IsNSFW (bool)`: Indicates whether the badge is not safe for work.
 - `Approved (bool)`: Indicates whether the badge has been approved.
 - `Tags (string)`: The tags used for finding the badge in searches.
 - `TagList (List<string>)`: The same as above, however split into a list of strings. This is read-only.
 - `FilesUpdated (bool)`: Indicates whether the badge files have been updated at some point.
 - `IsArchived (bool)`: Indicates whether the badge has been archived.
 - `DownloadURL (string)`: Provides a string that leads to the download location of the badge. This is read-only.
 - `PreviewImageURL (string)`: Provides a string that leads to the preview image location. This is read-only.