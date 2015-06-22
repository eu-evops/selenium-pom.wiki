## Install using maven

Add this to your pom.xml file

```xml
<dependency>
    <groupId>uk.sponte.automation</groupId>
    <artifactId>selenium-pom</artifactId>
    <version>1.0.4</version>
</dependency>
```

## Project setup

You will need to configure selenium-pom page factory. Selenium-POM comes with a default dependency injection mechanism which is very basic. It creates new objects for each dependency it needs. This means all your page sections and pages will be created per request.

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
* ie
* iexplore
* internet explorer

Please continue reading at [Page-Objects](Page-Objects)