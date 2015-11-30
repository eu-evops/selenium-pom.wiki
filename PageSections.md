Page sections are very similar to page objects, the only difference is that they don't describe the whole page, but instead, they describe distinct area on the page. 

## Why?

The main purposes are maintenance and reusability. Most of web pages would use partials or widgets - these are reusable views that are shared and included in pages and fed with data to populate them. When it comes to test automation it makes sense to use this approach to describe your test models in the same way. They won't always map 1:1 but at least you'll end up having some logical structure for your page objects.

## Usage

PageSections are no different to page objects. Define a class and define fields that expose PageElement's, WebElement's or other SubSections. The difference is that you embed your Section in the parent page or section class and provide a search context for it through FindBy annotations.

Few examples of how this is achieved:

```java
public class PageSection {
    // Below section will set its search context to an element with id of plainSection
    @FindBy(id = "plainSection")
    public PlainSection basedOnFindByAnnotation; 

    // Section defined with annotation - will set it's search context to the whole page
    @Section
    public ParentSection parent;

    // You can also expose an array of sections, this will find all instances of elements with class sectionListItem and expose them as List of sections
    @FindBy(className = "sectionListItem")
    @Section public List<SectionListItem> sectionList;
}
```

### Base class

You can use PageSection base class but it is not strictly necessary. The advantage is that you get helper methods that work on the container of the section. Following methods are exposed:

```java
public abstract class PageSection {
    // returns true if element is present on the page
    boolean isPresent();
    
    // returns element's text
    String getText();
    
    // waits until element is present on the page until the specified timeout in ms
    void waitFor(Integer timeout) throws TimeoutException;
    
    // wait until element is present using default timeout of 10 seconds
    void waitFor() throws TimeoutException;
    
    // waits until element is gone using default timeout of 10 seconds
    void waitUntilGone() throws TimeoutException;
    
    // waits until element is gone using specified timeout in ms
    void waitUntilGone(Integer timeout) throws TimeoutException;
}
```

## Example

We're going to look at google search example as it is one of the most popular websites and most people are familiar with it.

This is how google search results looks like:

![Google home](PageSections/google-home.png)

Below you can see an example of mapping that page to page objects and sections:

![Selenium-POM](PageSections/selenium-pom.png)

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