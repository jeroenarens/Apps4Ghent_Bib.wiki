# API Overview

## Root URL
All API methods are prefixed by the following url:
`http://honegger.elis.ugent.be/api/v1/`
Where `v1` indicates the current version of the API, to support future changes and deprecation without breaking existing external services.


## Basic querying
To support a broad range of applications, you can do simple queries that simply return all the resources in the database, or view specific details of a single resource.

To access a list of the resources, simply use a url without any identifier at the end, such as `/api/v1/items`.
To access individual items, append the identifier (eg bid in case of Borrowings) at the end of the URL:  `/api/v1/borrowings/1`

Most calls support a range of parameters, a list of parameters that are applicable to most calls is given below. Specific parameters for specific calls are documented under the section of each resource.

### Django Rest Framework Web UI
When simply visiting e.g. `/api/v1/borrowings` with a web browser, an html interface will be shown that gives a user-friendly way to browse the possibilities provided by the API. To use the API in an actual application where JSON data is expected, you need to include an `HTTP_ACCEPT header` set to `application/json` OR provide the `?format=json` GET parameter.

### Pagination
Pagination is enabled by default on every call that is made to the API and is set to a default size of 100 results. Because of pagination, the actual data that is returned is embedded in another JSON object under the `results` property. Additional top-level properties that are returned are `count`, which contains the total number of entries, `next`, which contains a url to the next page, and `previous`, which contains a url to the previous page.

**Pagination parameters**
* `page_size`: Splits the results up into pages of size `page_size`. Note that **pagination is enabled by default** and the default page_size is set to 100.
* `page`: In combination with `page_size` this returns the page that should be returned. Note that pages are counted from 0 and when a non-existing page is specified, no results will be returned. In case this parameter is not specified, page 0 is returned.

### Items
Items contain descriptions that the library can lend (such as books).

* **List all items** `/api/v1/items`
* **View item with id _34_** `/api/v1/items/34`

**Parameters**
* Items can be filtered on pretty much any field that is available in the Django _Item_ Model (look at the `Item` class in `Apps4Ghent_Library/apps4ghent/views.py` for details).
* `title`, `series_edition`: When filtering on title or series_edition, a simple case-insensitive search is performed.

### Item Copies
Item copies are a physical representation of an Item, such as a physical books.

* **List all item copies** `/api/v1/item-copies`
* **View item copy with barcode _45_** `/api/v1/item-copies/45`

**Parameters**
* Item copies can be filtered on every single attribute that is available in the ItemCopy model (look at the `ItemCopy` class in `Apps4Ghent_Library/apps4ghent/views.py` for details).

### Borrowers
Borrowers are (anonymised) representations of people who borrow a book.

* **List all borrowers** `/api/v1/borrowers`
* **View borrower with id _13_** `/api/v1/borrowers/13`

**Parameters**
* Borrowers can be filtered on every single attribute that is available in the Borrower model (look at the `Borrower` class in `Apps4Ghent_Library/apps4ghent/views.py` for details).

### Borrowings
A _Borrowing_ records data about a _Borrower_ borrowing an _ItemCopy_ from the library.

* **List all borrowings** `/api/v1/borrowings`
* **View borrowing with bid _23_** `/api/v1/borrowers/23`

**Parameters**
* Borrowings can be filtered on every single attribute that is available in the Borrowing model (look at the `Borrowing` class in `Apps4Ghent_Library/apps4ghent/views.py` for details).

### Libraries
Returns general information about a library like its (long,lat) coordinates, human-readable adres, name of the library and its _branch code_.

* **List all libraries** `/api/v1/libraries`
* **View library with branch code _F13_** `/api/v1/libraries/F13`

**Parameters**
* Libraries can be filtered on every single attribute that is available in the Library model (look at the `Library` class in `Apps4Ghent_Library/apps4ghent/views.py` for details).

### Sectors
A sector contains information about a sector (Dutch: wijk) of Ghent.

* **List all sectors** `/api/v1/sectors`
* **View sector with id _32_** `/api/v1/sectors/32`

**Parameters**
* Sectors can be filtered on every single attribute that is available in the Sector model (look at the `Sector` class in `Apps4Ghent_Library/apps4ghent/views.py` for details).

## More advanced querying (used by frontend)
In order to keep the amount of processing minimal on the frontend, also some specific API calls are provided that don't simply dump the data from the database but actually do something with it.

### Borrowed Items 
_Borrowed Items_ will only return _Items_ that were at least borrowed once. To make it easier for the frontend, lots of querying parameters will be provided.

Secondly, for every item a `borrowings` field is provided that returns a list of `Borrowing`S containing the following fields:
* `from_library`: Contains an identifier of the library from which this book was borrowed
* `to_sector`: Identifier of the sector to which the book was send when borrowed (eg: the sector of the house of the borrower of the book)
* `borrowing_count`: The number of times a borrowing happened for the given item from `from_library` to `to_sector`

**URL** `/api/v1/borrowed-items`

**Parameters**
* `from_date`: A date field in the `YYYY-MM-DD` format. When provided, only items that were borrowed from that day onward will be returned.
* `until_date`: A date field in the `YYYY-MM-DD` format. When provided, only items that were borrowed before (and including) the given day will be returned.
* `to_sector`: When given an id of a sector, only borrowings that move to the given sector will be returned.
* `from_library`: When given a branch code of a library, only borrowings that were lend from the given library will be returned.
* `sex`: Can be either M (male) or V (female). When given, only borrowings that were lend by a borrower that was of the given sex will be shown.
* `decade`: A year that specifies the decade (eg 1950, 1960, ...) a borrower was born. When given only borrowings of borrowers that were born in the given decade will be returned.
* `type`: When given only borrowings of items of the given type will be counted in the results.

**Examples** 
* Count the number of borrowings between every (library, sector) pair that were loaned after 03/10/2010  by male borrowers: `/api/v1/borrowed-items?from_date=2010-10-03&sex=M`

### Borrowing count per Item
This API was made to easily count the number of times a specific item was loaned. Using additional parameters, these counts can be filtered on e.g. properties of the borrowers or the book.

**URL** `/api/v1/items/borrowing-count`

**Parameters**
* The same set of parameters mentioned in _Borrowed Items_ applies here.

**Examples** 
* Count the number of times each item was loaned from the _Hoofdbibliotheek_ (has branch code _HB_) by a borrower born in the sixties: `/api/v1/borrowed-items?decade=1960&from_library=HB`

### Count the number of borrowers per sector
An API endpoint is provided to count the number of borrowers that are present in a given sector. Using additional parameters, only borrowers that fit a certain profile will be counted.

**URL** `/api/v1/borrowers/count`

**Parameters**
* Borrower counts can be filtered on every single attribute that is available in the Borrower model (look at the `Borrower` class in `Apps4Ghent_Library/apps4ghent/views.py` for details).