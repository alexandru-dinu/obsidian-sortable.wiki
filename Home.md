Welcome to the obsidian-sortable wiki!

## References
- [Wiki-like table sorting for electron-based app](https://stackoverflow.com/q/67097117)
- https://en.wikipedia.org/wiki/ISO_8601
- https://meta.wikimedia.org/wiki/Help:Sorting
- https://en.wikipedia.org/wiki/Help:Sorting#Example
- [`jquery.tablesorter.js`](https://phabricator.wikimedia.org/source/mediawiki/browse/master/resources/src/jquery.tablesorter/jquery.tablesorter.js)
    - [regexs](https://phabricator.wikimedia.org/source/mediawiki/browse/master/resources/src/jquery.tablesorter/jquery.tablesorter.js$798-825)
    - [date parser](https://phabricator.wikimedia.org/source/mediawiki/browse/master/resources/src/jquery.tablesorter/jquery.tablesorter.js$1241)

> The way items are sorted depends on the data type of the first rows. To determine the data type, the first 5 non-blank rows below the header are tested after loading the page and the most appropriate format is chosen. Mismatches are possible. The sort order of a column can be forced.