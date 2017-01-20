There are three main objects related to Themes in **SharpThemes**:
 - `ThemeGroup`
 - `Theme`
 - `ThemeInfo`

All of these objects have an overloaded `ToString()` function which returns their data in the standard JSON formatting they are retrieved in.

A **ThemeGroup** object contains the following fields:

 - `Count (uint)`: The number of results found for a particular search.
 - `Themes (List<Theme>)`: A list of the themes found from the search, ordered as specified.
 - `UserPriveledge`: The privilege level of the user making the request. For now this will always be null.

A **Theme** object contains the following fields:

 - `ID (uint)`: The ID associated with the theme.
 - `Name (string)`: The name of the theme.
 - `Description (string)`: The provided description of the theme.
 - `CreatedBy (string)`: The user who created the theme.
 - `Downloads (uint)`: The number of people who have downloaded the theme.
 - `IsNSFW (bool)`: Indicates whether the theme is not safe for work.
 - `Approved (bool)`: Indicates whether the theme has been approved.
 - `BackgroundMusic (string)`: The name of the background music of the theme (if any).
 - `HasBackgroundMusic (bool)`: Indicates whether the theme has associated background music.
 - `Tags (string)`: The tags used for finding the theme in searches.
 - `TagList (List<string>)`: The same as above, however split into a list of strings. This is read-only.
 - `Info (ThemeInfo)`: Contains extra information about the theme type. This is read-only.
 - `FilesUpdated (bool)`: Indicates whether the theme files have been updated at some point.
 - `IsArchived (bool)`: Indicates whether the theme has been archived.
 - `DownloadURL (string)`: Provides a string that leads to the download location of the theme. This is read-only.
 - `PreviewImageURL (string)`: Provides a string that leads to the preview image location. This is read-only.
 - `BackgroundMusicURL (string)`: Provides a string that leads to the background music file of the theme. This is read-only.

A **ThemeInfo** object contains the following fields:

 - `TopScreenType (ScreenType)`: The type of the top screen of the theme.
 - `TopScreenScrollType (ScrollType)`: The type of scrolling behaviour for the top screen of the theme.
 - `BottomScreenType (ScreenType)`: The type of the bottom screen of the theme.
 - `BottomScreenScrollType (ScrollType)`: The type of scrolling behaviour for the bottom screen of the theme.
 - `HasCustomFolders (bool)`: Indicates whether the theme has custom folders or not.
 - `HasCustomBorders (bool)`: Indicates whether the theme has custom borders or not.
 - `HasSFX (bool)`: Indicates whether the theme has any changed sound effects.

ThemeInfo has a few fields which are defined by custom enumerations **ScrollType** and **ScreenType**, which are defined as follows:

 - `ScrollType`
   - `.NormalScrolling = 0`
   - `.NoScrolling = 1`
   - `.Flipbook = 2`
   - `.SlowScrolling = 3`
   - `.FlipbookLoop = 4`
 - `ScreenType`
   - `.Default = 0`
   - `.SolidColour = 1`
   - `.Custom = 3`