# You must consider these programming rules for each view:
1. Every view must extend from a **Layout master**.
2. All text in the view must be a reference to the **lang** section. [See Defining Translation Strings.](https://laravel.com/docs/5.6/localization#defining-translation-strings)
3. Do not mix **html** tags with **PHP** code.
4. **Input data** must be validated in the view and in the model.
5. All styles will be indicated in **Sass**.
5. Model validation should be defined as a [string => string] array and each value set as a regex string rather than its second alternative.
7. There should be no files with multiple classes.
8. Every class must belong to a **namespace**.
9. All routes must have an alias with which they must always be called.
10. Every route must be associated with a controller.
11. The whole project must be written in English (included docs, comments, code, etc.).
12. Every data dictionary (lists, lang section, json, etc.) and set of declarations must be ordered alphabetically.
13. Every commit must have a comment that clearly explains the functionality that is being implemented.
14.Every **pull** request must be required **24h** before the weekly meeting.
