Page objects are very similar to page objects in selenium, in fact, you can use Selenium-POM to prepare existing selenium page objects. In order to use Selenium-POM, define a class and configure fields and helper methods. Then use PageFactory to return the page instance. Page factory wires up all the fields to code that will talk to the browser when you call it - there is not interaction with Selenium at the point where you initialise the page.

You can use PageElement or selenium's WebElement to expose html elements and use selenium's find by annotations:

```java
public class Homepage {
	
	// explicitly specify tagName
	@FindBy(tagName = "h1")
	public PageElement header;

	// This will find an element on the page using
	// name or id <div id="mainLayer" />
	public PageElement mainLayer;

	// This will wire up your element but won't expose it
	// outside of this class, you can still use it within
	// helper methods
	private PageElement nonAccessibleFromOutside;
	
	public String getNonAccessibleFromOutsideText() {
		return nonAccessibleFromOutside.getText();
	}

	// You can expose a list of PageElements
	@FindBy(tagName = "a")
	public List<PageElement> allLinks;

	// Expose a section
	@FindBy(id = "myCustomSectionElementId")
	public MyCustomSection myCustomSection;
	
	// Expose a list of sections
	@FindBy(css = ".listItem")
	public List<ListItem> listItems;

	// Expose elements inside a frame
    @Frame
    @FindBy(tagName = "iframe")
    public FrameSection iframe;
    
}
```

Continue reading about [Page Elements](Page-Elements)