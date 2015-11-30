Page sections are very similar to page objects, the only difference is that they don't describe the whole page, but instead, they describe distinct area on the page. 

## Why?

The main purposes are maintenance and reusability. Most of web pages would use partials or widgets - these are reusable views that are shared and included in pages and fed with data to populate them. When it comes to test automation it makes sense to use this approach to describe your test models in the same way. They won't always map 1:1 but at least you'll end up having some logical structure for your page objects.

## Example

We're going to look at google search example as it is one of the most popular websites and most people are familiar with it.

This is how google search results looks like:

![Google home](./wiki/Page-Sections/google-home.png)

Below you can see an example of mapping that page to page objects and sections:

![Selenium-POM](./wiki/Page-Sections/selenium-pom.png)

You can see following hierarchy of models:

* Homepage
	* SearchForm
		* query - text field
		* searchFor - method doing a search

* SearchResultsPage
	* resultsStats - page element with results statistics
	* SearchResults section
		* results - array with individual results
			* link
			* description
			* select method
			* getUrl method

With this structure it's very easy to write and navigate your test, example from java8:

```java
PageFactory pageFactory = new PageFactory();
Homepage homepage = pageFactory.get(Homepage.class);

homepage.searchForm.searchFor("selenium");

SearchResultsPage searchResults = pageFactory.get(SearchResultsPage.class);
searchResults.resultsStats.waitFor(); // This will wait for this element to appear on the page
Optional<SearchResult> searchResult = searchResults
	.results
	.stream()
	.filter(r -> r.getUrl().contains("seleniumhq.com"))
	.findAny();

if(!searchResult.isPresent()) {
	throw new RuntimeException("Could not find result with url containing seleniumhq.com");
}

// Calls get() on the optional to get SearchResult instance, and calls our helper select method to click on the result
searchResult.get().select();

```

Continue reading about [[Collections]]