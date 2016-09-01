Web Crawler
=================================================

For this project, you will extend your [[previous project|Project 2]] to support building your index from the web instead of a directory of text files. Your web crawler should process URLs in a **breadth-first** manner. You should not need to change your inverted index data structure or searching code for this project.

The input and output requirements of this project are identical to the previous project, except everywhere you had file paths you will have absolute URLs.

## Functionality ##

For this project, your code must pass all of the [[previous project requirements|Project 2]] and support the following additional functionality:

- Add support to build the inverted index from a seed URL instead of a directory using a web crawler.

- Use [sockets](https://docs.oracle.com/javase/8/docs/api/java/net/Socket.html) to download webpages over HTTP when crawling. It is acceptable to read the entire web page into memory at once.

  <em>You may NOT use the [`URL`](https://docs.oracle.com/javase/8/docs/api/java/net/URL.html) class to download the HTML, but you may use this class to parse and clean URLs (see the **Relative URLs** and **Unique URLs** sections below).</em>

- Process no more than 50 unique URLs (including the seed URL) total per seed. For some seeds, it is possible you will crawl fewer than 50 URLs.

- Convert all processed URLs to a consistent form (remove fragments, etc.) and do not process the same URL more than once. For example, if you already processed <http://cs.usfca.edu/~cs212/gutenberg/1228.htm> and encounter <http://cs.usfca.edu/~cs212/gutenberg/1228.htm#link2H_4_0006>, you should *not* re-process this URL and it should not count towards the total. 

- Use a **breadth-first** approach to crawling URLs. For example, suppose the seed URL has 49 or more URLs on the page. The first 49 URLs on the seed page (plus the seed URL itself) should be a part of the crawl. 

  *This is commonly done by keeping a queue of pending/unprocessed URLs to crawl. The seed should be the first URL added to this queue, and each unique URL found while crawling should be added to this queue. Crawling is then a matter of processing URLs from this queue until the queue is empty.*

- The web crawler should support convert relative URLs within a webpage into absolute URLs. See the **Relative URLs** section below for details.

- For each cleaned, unique URL that must be crawled:

  - Parse all of the URLs on the page, and add to the queue of URLs to process as appropriate. (You must do this before you remove the HTML tags.)

  - Remove any `style` and `script` segments and remove all of the HTML tags and entities.

  - Clean and parse the resulting text to populate the inverted index.
  
- The exact and partial search functionality should remain unchanged.

- Your program should still support building your index from a directory if provided.

Details regarding how to handle relative URLs and unique URLs for this project are below.

### Relative URLs ###

The majority of URLs on webpages are relative (i.e. specified relative to the current webpage URL). You will need to convert those relative URLs into an absolute URL. For this, you may use the `java.net.URL` class. For example, consider the following:

```
URL base = new URL("http://www.cs.usfca.edu/~sjengle/cs212/");
URL absolute = new URL(base, "../index.html");

// outputs http://www.cs.usfca.edu/~sjengle/index.html
System.out.println(absolute);
```

You must still use sockets in your web crawler. Do NOT use the `getContent()` or `openConnection()` methods in the `URL` class.

### Unique URLs ###

You should store a set of unique URLs to make sure you do not crawl the same web page twice. The fragment portion should be disregarded in this comparison. For example, the URL [`http://docs.python.org/2/library/string.html`](http://docs.python.org/2/library/string.html) is equivalent to the following:

```
http://docs.python.org/2/library/string.html#string.digits
http://docs.python.org/2/library/string.html#string.find
```

URLs that are not properly encoded further complicate the matter. The first URL below is not encoded, but the second URL is properly encoded:

```
http://foo.com/hello world/
http://foo.com/hello%20world/
```

The two URLs above lead to the same web page.

Thankfully, the `java.net.URI` will handle this encoding, and has methods that will allow you to ignore the fragment portions of URLs. You are allowed to use this class for that purpose.

## Execution ##

Your `main` method must be placed in a class named `Driver`. The `Driver` class should accept the following **additional** command-line arguments:

- `-url seed` where `-url` indicates the next argument is the seed URL that must be processed and added to an inverted index data structure. 
 
The command-line flag/value pairs may be provided in any order. **Your code should support all of the command-line arguments from the [[previous projects|Project 2]] as well.**

## Output ##

The output of your inverted index should be the same from the [[previous project|Project 2]]. However, you should only generate output files if the necessary flags are provided.

## Hints ##

If you have been keeping up with homework assignments, you will have already created much of the code necessary for this project.  

It is important to develop the project **iteratively** and to **test your code as you go**. The JUnit tests provided only test the entire project as a whole, not the individual parts. You are responsible for testing the individual parts themselves.

<table><tbody><tr><td>
:warning: When testing your code, only run the tests you are failing initially. If you run the tests too frequently, the web server could choose to start blocking you!
</td></tr></tbody></table>
