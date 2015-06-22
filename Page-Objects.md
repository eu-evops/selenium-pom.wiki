Page objects are very similar to page objects in selenium. Define a class and configure your fields and helper methods. Then use PageFactory to return a page instance. Page factory wires up your fields to the browser.

You use PageElement to expose html elements and use selenium's find by annotations to find elements in the HTML document:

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

