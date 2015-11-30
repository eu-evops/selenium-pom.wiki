## Install using maven

Add this to your pom.xml file

```xml
<dependency>
    <groupId>uk.sponte.automation</groupId>
    <artifactId>selenium-pom</artifactId>
    <version>2.0.0</version>
</dependency>
```

## Project setup

You will need to configure selenium-pom page factory. Selenium-POM comes with a default dependency injection mechanism which is very basic. It creates new objects for each dependency it needs using ```Class.newInstance()```. This means all your page sections and pages will be created per request.

Selenium-POM also comes with very basic WebDriver factory which only supports three different types of local browsers - firefox, chrome and internet explorer. However, you can write your own dependency factory and register with DefaultDepenendecyInjectorImpl or use something like google guice for a full blown solution. I will release selenium-pom-guice package at some point.

To add to your project and use default FirefoxDriver:

```java
PageFactory pageFactory = new PageFactory();

WebDriver driver = pageFactory.getDriver();
driver.navigate().to("http://www.google.com/ncr");

MyPageClass myPage = pageFactory.get(MyPageClass.class);
```

Above will configure default dependency management for PageFactory and use default WebDriverFactory. You can control which local browsers are used using following system property **selenium.webdriver**. It understands following, self-explonatory keys (case insensitive): 
* firefox
* chrome
* ie, iexplore or internet explorer

## WebDriver factory

Most people will want to use their own way of managing WebDriver instances. You can do it while still using default dependency injection, how you do it is as follows:

```java
DefaultDependencyInjectorImpl dependencyInjector = new DefaultDependencyInjectorImpl();
dependencyInjector.registerFactory(WebDriver.class,
                new DependencyFactory<WebDriver>() {
                    @Override
                    public WebDriver get() {
                        return new FirefoxDriver();
                    }
                });
```

That way you have full control over your WebDriver instance. The default implementation for WebDriverFactory can be found at https://github.com/sponte/selenium-pom/blob/develop/src/main/java/uk/sponte/automation/seleniumpom/dependencies/WebDriverFactory.java.

Please continue reading at [Page-Objects](Page-Objects)