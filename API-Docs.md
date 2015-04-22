
(Originally From)
https://docs.google.com/document/d/13qbr4lB4f8D7-FMcKrHDV68sFhf8hdsz4upr9tfHN-I/edit?pli=1

# Lexile Books API Documentation


## Why should I use this API?

### Titles Download Users
Using the API to retrieve Titles information is a replacement for the old Titles download that used to exist on the Lexile.com website.
There are many advantages the API has over the legacy Titles download.  Two of the most notable advantages are:

* You can retrieve only books that have been updated since your last retrieval process.
* You can retrieve a subset of the Titles database by using the available filters.

Generally speaking you should pull the books that have been updated since your last retrieval of titles.


### Everyone Else

Whether you are an educator, researcher, software developer, or a book geek, the API allows you to access the data you need, when you need it.  We are constantly measuring new books and updating bibliographic data. The API provides helpful new ways to ensure you are getting the latest data, without forcing you to sift through lots of records you don’t care about. 


## Howto Use the API for Titles

**This API allows you to retrieve the entire catalog, get only the new results since your last query, or get results for specific books by filtering on bibliographic data fields.  **

### Getting Started 

To get started you might choose to pull the entire catalog like so:
`\http://|api_url|/api/fab/2013-02-04/book/?format=json`

Then whenever you pulled data again you would add another parameter to the url called timestamp.
`\http://|api_url|/api/fab/2013-02-04/book/?timestamp__gte=2013-04-05&format=json`

This would retrieve all the books that were updated on or after 2013-04-05.  It is up to you to store the date you last updated titles information. 

**Important: The format for the date should be YYYY-MM-DD format.**

### About the API in General

Whether downloading the entire Titles database or searching only for Harry Potter books you will use the same API for both.  You will want to utilize different :ref:`filters` for each use case.  When doing a Titles download operation, you will most likely not be filtering by ISBN, word count, or number of pages.  These same fields would be useful however when searching for specific books.

The API is a simple REST interface.  Contained in the GET request will be the fields that you want to filter on. The response you will receive will be in JSON format.

###Constructing the Query
The base url for all queries will be:
`\http://|api_url|/api/fab/2013-02-04/<resource>/?<filters>&format=json`
**Important: You should ALWAYS append format=json to your queries**

###Resource Types
There are a total of three resources
* book_resource
* category_resource
* serial_resource

The two resources that will be used the most are book_resource and category_resource.  For more in depth information on filters and resources please see the resources documentation. 

An example query for finding books that have a lexile measure between 600L and 900L would be as follows:
`\http://|api_url|/api/fab/2013-02-04/book/?lexile__lte=900&lexile__gte=600&format=json`

This would return all the books that have a lexile measure between 600L and 900L inclusively. You can also leave off filters on your request to get all the books. For example:
`\http://|api_url|/api/fab/2013-02-04/book/?format=json`
###Understanding the Response
The API will return a JSON response for each query.  Lets take a look at a sample response.
```
      {"meta": 


      {"limit": 20, "next": null, "offset": 0, "previous": null, "total_count": 1}, 
      "objects": 
          [
              {
                  "ISBN": "1234567890", 
                  "ISBN13": "9781234567890", 
                  "author": "Author, Fake", 
                  "booktype": "Fiction", 
                  "call_number": "", 
                  "categories": 
                      [{"id": 1, "name": "Action", "resource_uri": "/api/fab/2013-02-04/category/1/"}], 
                  "categories_display": "", 
                  "copyright": "2013", 
                  "id": 1, 
                  "keyword": "", 
                  "language": "", 
                  "lexile": 1000, 
                  "lexile_code": "", 
                  "lexile_code_spanish": "",       
                  "lexile_display": "1000L",
                  "lexile_spanish": null, 
                  "max_age": null, 
                  "min_age": null, 
                  "pages": 5, 
                  "publisher": 
                  "Fake Publisher", 
                  "resource_uri": "/api/fab/2013-02-04/book/1/", 
                  "serial": 1, 
                  "series": "", 
                  "summary": "This is a sample summary", 
                  "timestamp": "2013-05-04T17:43:50", 
                  "title": "Test Book", 
                  "word_count": 400, 
                  "word_count_spanish": null
              }
          ]
      }
```  
We will mainly cover the meta data in the response in this section.  For more details about the book object itself please refer to the resources documentation. Lets take a look at just the meta block.

`     {"meta":{"limit": 20, "next": null, "offset": 0, "previous": null, "total_count": 1}`

In the meta object you will find key pieces of information about your result.

* **limit**: By default only 20 objects are sent back in each response.  You can increase or decrease this limit by supplying a limit filter on your query.  
* **next**:  The url for you to fetch the next set of results in your query.  This url will not be a fully qualified url but instead relative to the base url we discussed earlier.  If the value is none there is not another set of results and you have reached the last "page"
* **offset**: The number of records you are offsetting this result by.  For example if you had a limit of 20 and there were 100 total records.  If you had an offset of 60 that would mean you are looking at records 61-80.
* **previous**: Same as next but refers to the previous set of results. If this is null there are no previous sets available.
* **total_count**:  The total number of results in the query.  For example if you had a query that generated 100 results this number would be 100.

A field that is not explained in the resources documentation that should be noted here is resource_uri.  You will notice in our sample response there is a resource_uri for the category and the book.  This is the url you will use to obtain information about that particular object.  Like the next and previous urls, this is not fully qualified and is relative to the base url discussed earlier.

##Example Queries 
The following are just some example queries to get you started on the right track.

* Find a book by its ISBN:

`\http://|api_url|/api/fab/2013-02-04/book/?format=json&ISBN=0743906608`

* Find Books with a lexile measure between 600L and 800L:

`\http://|api_url|/api/fab/2013-02-04/book/?lexile__lte=800&lexile__gte=600&format=json`

* Find Books with an author where the name contains John:

`\http://|api_url|/api/fab/2013-02-04/book/?author__contains=John&format=json`

* Find Spanish language books with number of pages less than or equal to 30:

`https://|api_url|/api/fab/2013-02-04/book/?language=Spanish&pages__lte=30&format=json`

* Retrieve all the books:

`\http://|api_url|/api/fab/2013-02-04/book/?format=json`

* Retrieve all the books last updated on or after May 5th, 2013:

`\http://|api_url|/api/fab/2013-02-04/book/?timestamp__gte=2013-04-05&format=json`

* Get all categories:

`https://|api_url|/api/fab/2013-02-04/category/?format=json`

* Filter category to what you want by name:

`https://|api_url|/api/fab/2013-02-04/category/?format=json&name__contains=Lifestyles`

## Resources
Resources are the objects you will pulling down when accessing the API.  There are three specific resources.  Each one is detailed below.

### Book Resource
This is the resource you will likely be using most often.  This represents a book.

```
> Field                	Type     	Filter	Description
> ISBN                 	string   	ALL	International Standard Book Number
> booktype		string   	ALL	Booktype, e.g. Fiction
> lexile_code		string   	n/a	Lexile Code, e.g. GN (graphic novel)
> series		string   	ALL	Book Series, if any
> lexile_code_spanish	string		n/a	Lexile Code for Spanish Lexile measure if available
> word_count		integer		ALL	Number of words contained in the book
> keyword		string		ALL	List of keywords
> serial		integer		gt       	Serial Number this Resource was last modified on
> id			integer		n/a	ID
> max_age	 	integer		ALL	Max age of book
> call_number		string		n/a	Call Number
> copyright		string		n/a	Copyright year
> author		string		ALL	Book Author(s)
> lexile		integer		ALL	Lexile Measure
> categories_display	string		n/a	List of categories
> timestamp		datetime 	gt, gte	Date/time the book record was last modified
> min_age		integer		ALL	Minimum age of book
> pages			integer		ALL	Number of pages contained in the book
> categories		related		ALL	List of URIs or individually nested resource data
> publisher		string		ALL	Book publisher
> language		string		ALL	Book's written language
> ISBN13		string		ALL	13-digit ISBN
> lexile_spanish	integer		n/a	Spanish Lexile Measure
> word_count_spanish   	integer		n/a	Number of words in Spanish version of book
> summary		 string		n/a	Summary of the book
> title			string		ALL	Book Title
> resource_uri		string		n/a	The resource url for accessing this resource directly
```

## Category Resource
```
> Field			Type		Filter	Description
> resource_uri		string		n/a	The resource url for accessing this resource directly
> id			integer		n/a	ID
> name			string		ALL	Category name
```
## Serial Resource

Each time a resource is created or modified, a serial on that type of resource is incremented and assigned to the modified resource. This Resource the value of the latest serial for every type of SequencedResource.

```
`Field			Type		Filter	Description`
`serial			integer		n/a	Serial value of the latest update for this resource`
`resource_uri		string		n/a	The resource url for accessing this resource directly`
`id			integer		n/a	ID`
`name			string		n/a	Name the sequence belongs to (e.g. "book").`
```

 
## Filters
Filters are how you will search and limit your results when using the API.  Below is a list of filters and how they work

**Important: Filters append to the field being filtered in the following format: **
` <field>__<filter>=<value>`


```
> Filter		Description
> gt		greater than
> gte		greater than or equal to
> lt		less than
> lte		less than or equal to
> contains	contains the value 
```

**Important: Everything is case sensitive so make sure that you use the correct case. **

