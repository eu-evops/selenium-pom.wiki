
## How do I use it ##

Create a sample page object and expose properties:

Homepage.java

```java
public class Homepage {
    @FindBy(tagName = "title")
    public PageElement title;
}
```

Application.java

```java
public static class Application {
    public static void main(String[] args) {
        WebDriver driver = new FirefoxDriver();
    }
}
```