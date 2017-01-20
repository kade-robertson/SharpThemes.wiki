There are three main objects related to Splashes in **SharpSplashes**:
 - `SplashGroup`
 - `Splash`

All of these objects have an overloaded `ToString()` function which returns their data in the standard JSON formatting they are retrieved in.

A **SplashGroup** object contains the following fields:

 - `Count (uint)`: The number of results found for a particular search.
 - `Splashes (List<splash>)`: A list of the splashes found from the search, ordered as specified.
 - `UserPriveledge`: The privilege level of the user making the request. For now this will always be null.

A **Splash** object contains the following fields:

 - `ID (uint)`: The ID associated with the splash.
 - `Name (string)`: The name of the splash.
 - `Description (string)`: The provided description of the splash.
 - `CreatedBy (string)`: The user who created the splash.
 - `Downloads (uint)`: The number of people who have downloaded the splash.
 - `IsNSFW (bool)`: Indicates whether the splash is not safe for work.
 - `Approved (bool)`: Indicates whether the splash has been approved.
 - `Tags (string)`: The tags used for finding the splash in searches.
 - `TagList (List<string>)`: The same as above, however split into a list of strings. This is read-only.
 - `VariationPreviews (List<string[]>)`: A list of the different variations for the splash. Each entry is an array of length two, where the first item is a link to the top screen preview and the second item is a link to the bottom screen preview.
 - `FilesUpdated (bool)`: Indicates whether the splash files have been updated at some point.
 - `IsArchived (bool)`: Indicates whether the splash has been archived.
 - `DownloadURL (string)`: Provides a string that leads to the download location of the splash. This is read-only.

Any **Splash** object also has a function called `GetDownloadVariationURL(uint variation)`. If the splash has more than one variation, you can use this to obtain the specific download link for that variation. The indices are zero-indexed, so calling `GetDownloadVariationURL(0)` is identical to using the `DownloadURL` property.