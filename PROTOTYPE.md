Welcome to the wbdv-sp21-project-frontend wiki!

The project is built using the Google Books API. 


## **API Details**

We are using Google Books API for the search criteria. Google Books has the vision to digitize the world's books. You can use the Google Books API to search content.

Performing a search:

You can perform a volumes search by sending an HTTP GET request to the following URI:

https://www.googleapis.com/books/v1/volumes?q=search+terms

This request has a single required parameter:

q - Search for volumes that contain this text string. There are special keywords you can specify in the search terms to search in particular fields, such as:

intitle: Returns results where the text following this keyword is found in the title.

inauthor: Returns results where the text following this keyword is found in the author.

inpublisher: Returns results where the text following this keyword is found in the publisher.

subject: Returns results where the text following this keyword is listed in the category list of the volume.

isbn: Returns results where the text following this keyword is the ISBN number.

lccn: Returns results where the text following this keyword is the Library of Congress Control Number.

oclc: Returns results where the text following this keyword is the Online Computer Library Center number.

Here is an example of searching for Daniel Keyes' "Flowers for Algernon":

GET https://www.googleapis.com/books/v1/volumes?q=flowers+inauthor:keyes&key=yourAPIKey

**Response:**

If the request succeeds, the server responds with a 200 OK HTTP status code and the volume results:

200 OK

{
 "kind": "books#volumes",

 "items": [

  {
   "kind": "books#volume",

   "id": "_ojXNuzgHRcC",

   "etag": "OTD2tB19qn4",

   "selfLink": "https://www.googleapis.com/books/v1/volumes/_ojXNuzgHRcC",

   "volumeInfo": {

    "title": "Flowers",

    "authors": [

     "Vijaya Khisty Bodach"

    ],

   ...

  },

  {

   "kind": "books#volume",

   "id": "RJxWIQOvoZUC",

   "etag": "NsxMT6kCCVs",

   "selfLink": "https://www.googleapis.com/books/v1/volumes/RJxWIQOvoZUC",

   "volumeInfo": {

    "title": "Flowers",

    "authors": [

     "Gail Saunders-Smith"

    ],

    ...

  },

  {

   "kind": "books#volume",

   "id": "zaRoX10_UsMC",

   "etag": "pm1sLMgKfMA",

   "selfLink": "https://www.googleapis.com/books/v1/volumes/zaRoX10_UsMC",

   "volumeInfo": {

    "title": "Flowers",

    "authors": [

     "Paul McEvoy"

    ],

    ...

  },

  "totalItems": 3

}



## Search

The search feature allows you to search for specific books or books that contain information and phrases that you need for research or other purposes. When using the search feature, you can either enter the title of a specific book or author or enter phrases or topics to locate books that mention your keywords. You may also be able to browse pages inside the book to see if it contains the information you need, or have the option to purchase the book, based on the publisher's preferences.


## Summary Results

Simply enter keywords related to the book(s) you are searching for (such as author, title, subject, etc.) and click on "Search Books." The result is a list of all the books containing the keyword as the value of at least one of the parameters. Each result will display a short description regarding the book and other details such as author, preview available or not, published date, etc.  

The record on the results screen will indicate how much of the book is available digitally: "No preview available," "Limited preview" or "Full view". By clicking on the book title link or the cover thumbnail image, users are taken directly to the "Preview this book" or "Read this Book" page. This is where, depending on copyright and availability, users can search the full text of a book and read selected passages or the entire book.

From the "About this book" section, researchers can read a summary of the book, browse the table of contents (TOC), view references from Web pages, find book reviews, explore other editions, see references to the book from other books, and scholarly articles, discover related books, search-related key terms, and locate places mentioned in the book via Google Maps. A "Search in this book" window is also featured in the "About this book" section.

## Detail results

In response to search queries, Google Books allows users to view full pages from books in which the search terms appear if the book is out of copyright or if the copyright owner has given permission. If Google believes the book is still under copyright, a user sees "snippets" of text around the queried search terms. All instances of the search terms in the book text appear with a yellow highlight.

The four access levels used on Google Books are:

Full view: Books in the public domain are available for "full view" and can be downloaded for free. In-print books acquired through the Partner Program are also available for full view if the publisher has given permission, although this is rare.

Preview: For in-print books where permission has been granted, the number of viewable pages is limited to a "preview" set by a variety of access restrictions and security measures, some based on user-tracking. Usually, the publisher can set the percentage of the book available for preview. Users are restricted from copying, downloading, or printing book previews. A watermark reading "Copyrighted material" appears at the bottom of pages. All books acquired through the Partner Program are available for preview.

Snippet view: A "snippet view" – two to three lines of text surrounding the queried search term – is displayed in cases where Google does not have the permission of the copyright owner to display a preview. This could be because Google cannot identify the owner or the owner declined permission. If a search term appears many times in a book, Google displays no more than three snippets, thus preventing the user from viewing too much of the book. Also, Google does not display any snippets for certain reference books, such as dictionaries, where the display of even snippets can harm the market for the work. Google maintains that no permission is required under copyright law to display the snippet view.

No preview: Google also displays search results for books that have not been digitized. As these books have not been scanned, their text is not searchable and only the metadata such as the title, author, publisher, number of pages, ISBN, subject and copyright information, and in some cases, a table of contents and book summary is available. In effect, this is similar to an online library card catalog.








