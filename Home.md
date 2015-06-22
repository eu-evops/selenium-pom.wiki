## What is it ##

Selenium POM (Page Object Model) is a Java framework that provides ability to describe your web application as a hierarchy of models. It also adds helper methods for most common functions such us double click, or get value.

You might be thinking _but selenium already has [Page Object Model](https://code.google.com/p/selenium/wiki/PageObjects), why would I use another framework?_ And you would be partially right. Selenium does indeed provide page object model but it is limited to a flat structure of models. What Selenium-POM provides is an ability to describe your page as a hierarchy of models. For example, have a look at google's search results page:

![Google search results page](https://cdn.pbrd.co/images/8mWndwr.png)

This can be broken into following model classes:

![Visual](https://raw.githubusercontent.com/wiki/sponte/selenium-pom/images/selenium-pom.png)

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

Please continue reading: [setup](setup.md)