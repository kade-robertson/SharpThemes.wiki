Most of the work gets done in the **ThemeClient** class.

Note that the below is applicable to Themes, Splashes and Badges, so you can substitute `DoThemeThing()` with `DoSplashThing` and it will be an existing function. Because of this, I will be documenting just one set of the functions. 

Also, all of these functions are asynchronous, so you will have to use them in their async form or (if you have to) use `Task.Run(() => func()).Result` to use them synchronously. Because all of them are async, assume that all return types are wrapped in a Task, i.e. `ThemeGroup` means `Task<ThemeGroup>`.

`ThemeGroup SearchThemes(string text = "", SortBy sorting = default(SortBy), string username = "", int page = 1)`
 - The `text` input should be the search terms to filter down the results.
 - The `sorting` input should be the way you would like to sort the results, either by downloads (`SortBy.Downloads`) or by recently uploaded (`SortBy.RecentlyUploaded`). The default is to sort by most recent.
 - The `username` input can be used to only search themes by a particular user.
 - The `page` input determines what page of results is shown.
 - This will return a `ThemeGroup` object containing the first page of results.

`ThemeGroup GetMostRecentThemes(int page = 1)`
 - The `page` input determines what page of results is shown.
 - This will return a `ThemeGroup` object containing the first page of themes, ordered by most recent.

`ThemeGroup GetMostPopularThemes(int page = 1)`
 - The `page` input determines what page of results is shown.
 - This will return a `ThemeGroup` object containing the first page of themes, ordered by most popular.