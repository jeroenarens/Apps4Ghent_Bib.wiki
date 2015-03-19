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

**Global parameters**
* `page_size`: Splits the results up into pages of size `page_size`. Note that **pagination is enabled by default** and the default page_size is set to 100.
* `page`: In combination with `page_size` this returns the page that should be returned. Note that pages are counted from 0 and when a non-existing page is specified, no results will be returned. In case this parameter is not specified, page 0 is returned.

### Items
Items contain descriptions that the library can lend (such as books).

* **List all items** `/api/v1/items`
* **View item with BB_number _10973629AHG_** `/api/v1/items/10973629AHG`

### Item Copies
Item copies are a physical representation of an Item, such as a physical books.

* **List all item copies** `/api/v1/item-copies`
* **View item copy with barcode _029836291010_** `/api/v1/item-copies/029836291010`

### Borrowers
Borrowers are (anonymised) representations of people who borrow a book.

* **List all borrowers** `/api/v1/borrowers`
* **View borrower with id _13_** `/api/v1/borrowers/13`

### Borrowings
A _Borrowing_ records data about a _Borrower_ borrowing an _ItemCopy_ from the library.

* **List all borrowings** `/api/v1/borrowings`
* **View borrowing with bid _23_** `/api/v1/borrowers/23`

### Reservations
A _Borrowing_ records data about a _Borrower_ who reserved an _ItemCopy_ from the library.

* **List all reservations** `/api/v1/reservations`
* **View borrowing with id _43_** `/api/v1/reservations/43`

## More advanced querying (used by frontend)
In order to keep the amount of processing minimal on the frontend, also some specific API calls are provided that don't simply dump the data from the database but actually do something with it.

### Borrowed Items 
_Borrowed Items_ will only return _Item_S that were at least borrowed once. To make it easier for the frontend, lots of querying parameters will be provided.

Secondly, for every item a `borrowings` field is provided that returns a list of `Borrowing`S containing the following fields:
* `from_library`: Contains an identifier of the library from which this book was borrowed
* `to_sector`: Identifier of the sector to which the book was send when borrowed (eg: the sector of the house of the borrower of the book)
* `borrowing_count`: The number of times a borrowing happened for the given item from `from_library` to `to_sector`

**URL** `/api/v1/borrowed-items`

**Parameters**
* `from_date`: A date field in the `YYYY-MM-DD` format. When provided, only items that were borrowed from that day onward will be returned.
* `until_date`: A date field in the `YYYY-MM-DD` format. When provided, only items that were borrowed before (and including) the given day will be returned.
* `sector`: When given an id of a sector, only borrowings that move to the given sector will be returned.
* *TODO*: ordering, limit

### Borrowed Items borrowings
Because we sometimes don't need to know the actual items that were borrowed, you can also fetch a list of borrowings containing the following fields:
* `from_library`: Contains an identifier of the library from which an item was borrowed
* `to_sector`: Identifier of the sector to which an item was send when borrowed (eg: the sector of the house of the borrower of the book)
* `borrowing_count`: The number of times a borrowing happened from `from_library` to `to_sector`

**URL** `/api/v1/borrowed-items/borrowings`

**Parameters**
* The same list of parameters as for the _Borrowed Items_ applies.

### Borrowing counts
Sometimes we're only interested in the actual number of borrowings that happened, in this case the following URL can be used:

**URL**: `/api/v1/borrowed-items/borrowings/count`

This simply returns a single number contain a count of all the borrowings that apply to the given parameters.

**Parameters**
* The same list of parameter applies as for the _Borrowed Items_.
