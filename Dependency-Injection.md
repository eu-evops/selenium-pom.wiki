Selenium-POM has basic DependencyInjection but you should use something more sophisticated. I've used https://github.com/google/guice and it works very well. 

Regardless which framework you use for managing your dependencies, you will have to wrap it in a class that implements following interface:

```
public interface DependencyInjector {
    <T> T get(Class<T> klass) throws InjectionError;
}
```

This overwrites Selenium-POM dependency injection all together and hands it over to your custom implementation. You can find example Google Guice integration at https://github.com/sponte/selenium-pom-example, specifically under https://github.com/sponte/selenium-pom-example/blob/master/src/test/java/GoogleGuiceDependencyInjectionTest.java