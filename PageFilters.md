Page Filters allow you to use different page implementations depending on runtime conditions. An example would be a Desktop and mobile version of the same page. Both pages allow you to login to the application, but their underlying HTML implementation might be different. 

Your desktop page implementation might look as follows:

```java
public class Login {

  @FindBy(name = "username")
  private PageElement username;

  @FindBy(name = "password")
  private PageElement password;

  public void Login(String username, String password) {
    this.username.set(username);
    this.password.set(password);
    this.password.submit();
  }
}
```

Your mobile page has same functionality allowing you to login in, however HTML is build differently under the hood. In this situation, you can extend Login page for mobile using PageFilters:

```java
@PageFilter(RunningOnMobilePageValidator.class)
public class MobileLoginPage extends LoginPage {
  @FindBy(name = "mobileUsername")
  private PageElement username;

  @FindBy(name = "mobilePassword")
  private PageElement password;
}
```

And page filter implementation:

```java
public class RunningOnMobilePageValidator implements Validator {
    public boolean isValid() {
        return System.getProperty("RunningOnMobile", "true").equalsIgnoreCase("true");
    }
}
```

With above approach, PageFactory, when asked for LoginPage, will find all subclasses of Login page, sort them by the number of PageValidator annotations (you can pass multiple validators), and return the first implementation that returns true for all validations. If none of the validators pass, LoginPage will be displayed.

Continue reading at [Page Factory](PageFactory).