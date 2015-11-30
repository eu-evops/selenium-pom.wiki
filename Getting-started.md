## Example - Google ##

![selenium pom](https://raw.githubusercontent.com/wiki/sponte/selenium-pom/images/selenium-pom.png)

When you look at the page, you can visually break it down into areas:

- Header
- Authentication
- Search results
- Wikipedia

With selenium PageFactory, you can expose search results as follows:

```java
public class GoogleSearchResults {
    @FindBy(css = 'h3.r')
    List<WebElement> results;
}
```

This gives you access to all search result links on the page, but if you wanted to access link description? You would need to add a second field:

```java
public class GoogleSearchResults {
    @FindBy(css = 'h3.r')
    List<WebElement> results;

    @FindBy(css = 'div.rc .s .st')
    List<WebElement> resultDescriptions;
}
```

Now in order to find search result description for a link with certain url, you would have to do something like this:

```java
GoogleSearchResults searchResults = PageFactory.initElements(driver, GoogleSearchResults.class);
System.out.printf("Found %d results%n", searchResults.results.size());

for(int i=0; i<searchResults.results.size(); i++) {
    if(searchResults.results.get(i).getAttribute("href").contains("wikipedia")) {
        String resultDescription = searchResults.resultDescriptions.get(i).getText();
        System.out.println("Found result with description: " + resultDescription);
        break;
    }
}
```

With Sponte Selenium-POM you can define a collection of SearchResult objects as follows:

```java
PageFactory pageFactory = new PageFactory();
Homepage homepage = pageFactory.get(Homepage.class);
homepage.searchForm.searchFor("selenium");

SearchResultsPage searchResultsPage = pageFactory.get(SearchResultsPage.class);
searchResultsPage.resultStats.waitFor();

System.out.printf("Found %d results%n", searchResultsPage.searchResults.results.size());

Optional<SearchResult> searchResult = searchResultsPage
        .searchResults
        .results
        .stream()
        .filter(result -> result.getUrl().contains("wikipedia"))
        .findAny();

if(!searchResult.isPresent())
    throw new RuntimeException("Could not find a link with wikipedia in url");

searchResult.get().select();
```

Please refer to [TestPage.java](src/test/java/uk/sponte/automation/seleniumpom/testobjects/pages/TestPage.java) for more examples


Continue reading at [Setup](Setup)