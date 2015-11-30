This is an object you will use the most. It is responsible for managing and instantiating your page objects.

## Basic usage

PageFactory comes out of the box comes preconfigured with very basic WebDriverFactory - an object responsible for creating and managing selenium WebDriver, and also very basic implementation of [dependency injection](https://en.wikipedia.org/wiki/Dependency_injection). You can use it by instantiating a new instance of the class and asking it to produce pages:

```java
PageFactory pageFactory = new PageFactory();
Homepage homepage = pageFactory.get(Homepage.class);
```

Above code will initialise a new instance of a factory (only need to do it once) and will return initialised version of the Homepage object.

With an instance of ```PageFactory``` you can do two things.

* Instantiate objects
```
MyPageObject myPageObject = pageFactory.get(MyPageObject.class);
```
* Get WebDriver instance
```
WebDriver driver = pageFactory.getDriver();
```

## Customise PageFactory

There are two things you can customise.

### Object Factories

Selenium-POM provides a way of specifying factories for certain objects but **only if you use default dependency injection included in the framework**. Main example here being WebDriver but it's not limited to WebDriver. Factories can be used for any objects that PageFactory might use.

Most people won't be happy with running tests locally using FirefoxDriver or ChromeDriver. On large scale projects you should be using [Selenium Grid](https://github.com/SeleniumHQ/selenium/wiki/Grid2). If you use Selenium Grid you know that in order to configure WebDriver, you need to create DesiredCapabilities object and use RemoteWebDriver instance. Out of the box PageFactory uses built-in WebDriverFactory which does not support this functionality at the moment. What you can do is implement your own and register with PageFactory:

```java
public class MyCustomWebDriverFactory implements DependencyFactory<WebDriver> {
    private WebDriver driver;

    public WebDriverFactory() {
    }

    public WebDriver get() {
        if(this.driver != null) {
            return this.driver;
        } else {
            this.driver = this.createNewDriver();
            return this.driver;
        }
    }

    private WebDriver createNewDriver() {
        String webdriverProperty = System.getProperty("selenium.webdriver", "firefox");
        return (WebDriver)(webdriverProperty.equalsIgnoreCase("chrome")?new ChromeDriver():(!webdriverProperty.equalsIgnoreCase("ie") && !webdriverProperty.equalsIgnoreCase("iexplore") && !webdriverProperty.equalsIgnoreCase("internet explorer")?new FirefoxDriver():new InternetExplorerDriver()));
    }
}
```

Now to use your custom factory, just register with PageFactory:

```
PageFactory pageFactory = new PageFactory(new MyCustomWebDriverFactory());
```

Now you have complete control over your WebDriver instance, you can implement the behaviour you want and plug it into selenium-pom framework.

For more information on WebDriverFactory please visit [WebDriverFactory](WebDriverFactory) page.

### Dependency injection

Selenium-POM uses [Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection). Default implementation uses [newInstance()](https://docs.oracle.com/javase/8/docs/api/java/lang/Class.html#newInstance--) method on the class objects when you ask it for page object models, for instance following code:

```
pageFactory.get(Homepage.class)
```

would call

```
Homepage.class.newInstance()
```

It would then use created object to link it to WebDriver calls.

There is an obvious drawback here - if your page object has a constructor expecting arguments - this would fail. This is where you'd need to implement [DependencyInjector](src/main/java/uk/sponte/automation/seleniumpom/dependencies/DependencyInjector.java).

For more information on DependencyInjection, please visit [Dependency Injection](Dependency-Injection) page.
