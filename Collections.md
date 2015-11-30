Collections are one of the most important aspects why you should use Selenium-POM. Looking at google search results example:

```java
public class SearchResultsPage {
    public PageElement resultStats;

    @FindBy(id = "center_col")
    public SearchResults searchResults;
}
```

You can see that we're binding searchResults page section inside an element with id "center_col". Now if you look at the implementation of SearchResults:

```java
public class SearchResults extends PageSection {
    @FindBy(css = "div.rc")
    public List<SearchResult> results;
}
```

You can see we're exposing a list of page sections. Now drilling further down:

```java
public class SearchResult extends PageSection {
    @FindBy(css = ".r a")
    private PageElement link;

    @FindBy(css = ".st")
    public PageElement description;

    public void select() {
        this.link.click();
    }

    public URL getUrl() {
        try {
            return new URL(this.link.getAttribute("href"));
        } catch (MalformedURLException e) {
            e.printStackTrace();
        }

        return null;
    }
}
```

As you can see, some of the elements are marked private - from testing perspective, we want to have access to the URL object for each search result. Instead of doing that in your test code - responsibility is handed over to the lowest level - the search result itself. Now your tests don't have to convert and handle errors themselves - it happens inside the model class, it gives you freedom to filter your search results using example code:

```java
Optional<SearchResult> searchResult = searchResultsPage
                .searchResults
                .results
                .stream()
                .filter(result -> result.getUrl().getHost().equals("en.wikipedia.org"))
                .findAny();

        if(!searchResult.isPresent())
            throw new RuntimeException("Could not find a link with wikipedia in url");

        searchResult.get().select();
```

As you can see from the example above, we deal with objects that are directly connected to test requirements. Here we wanted to select a result from wikipedia. We have asked search results page for list of results, and we asked each search result to give us it's URL - but not as a string - as an URL object - that way if result does not provide a valid URL, searchResult itself will handle the error, possibly throwing exception which means our test would fail before we even got to assert anything - fail early!

This approach becomes even more powerful when we talk about dates, numbers, currencies, custom objects. By returning preprocessed information, our test code is shorter and more concise, easier to maintain and cleaner.

I strongly advise to make an effort and do as much pre-processing inside the models as possible and not expose WebElements / PageElements directly if you don't have to. I have created an issue that might be implemented in the future: https://github.com/sponte/selenium-pom/issues/11.


Continue reading about [Page Elements](Page-Elements).