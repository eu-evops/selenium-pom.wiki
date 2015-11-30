This is an object you will use the most. It is responsible for managing and instantiating your page objects.

## Basic usage

PageFactory comes out of the box comes preconfigured with very basic WebDriverFactory - an object responsible for creating and managing selenium WebDriver, and also very basic implementation of [dependency injection](https://en.wikipedia.org/wiki/Dependency_injection). You can use it by instantiating a new instance of the class and asking it to produce pages:

```java
PageFactory pageFactory = new PageFactory();
Homepage homepage = pageFactory.get(Homepage.class);
```

Above code will initialise a new instance of a factory (only need to do it once) and will return initialised version of the Homepage object.