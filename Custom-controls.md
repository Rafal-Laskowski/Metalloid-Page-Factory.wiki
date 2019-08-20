Vanilla Selenium allows you to annotate elements with `@FindBy` annotation to find `WebElement` interface type.

Metalloid takes this solution even further. Now, you can create a custom control, without any restrictions.

First, you need to create a class which extends the `Control` class.
I will create a `Button` control. However, you can create anything. If the `Control` you want to implement is more complicated then you should read about the `Components` section.

`Control.class` implementation:
```
public class Control {
	private final By locator;
	private final int index;
	protected final WebDriver driver;

	public Control(WebDriver driver, By locator) {
		this(driver, locator, 0);
	}

	public Control(WebDriver driver, By locator, Integer index) {
		this.locator = locator;
		this.index = index;
		this.driver = driver;
	}

	public WebElement element() {
		return driver.findElements(locator).get(index);
	}

	public boolean exists() {
		return driver.findElements(locator).size() > 0;
	}

	public boolean visible() {
		if (exists())
			return element().isDisplayed();
		return false;
	}

	public void click() {
		this.element().click();
	}

	public String getText() {
		return this.element().getText();
	}

```

As you can see, `Control` has already few methods implemented like `visible` or `getText()`. The method `element()` is to return `WebElement` if you need to. However, I advise to not expose the `WebElement` and rather encapsulate it in your custom control.

Now, let's create a simple `Button` control.

```
public class Button extends Control {
	
	public Button(WebDriver driver, By by) {
		super(driver, by);
	}
	
	public Button(WebDriver driver, By by, Integer integer) {
	    super(driver, by, integer);
	}
}
```

The 2-argument constructor is required for the `WebDriver` to be able to find the `WebElement` and encapsulate it into the `Button.class`.
The 3-argument constructor is used when you search for `List<Button>` which is a list of your custom class. 

The constructors are invoked internally by `PageFactory.init()` method. You do not have to call them directly in any way. Using `Java Reflection API`, `MetalloidControlDecorator.class` creates an instance of an object and updates the value in your `PageObject` based on `@FindBy` annotation.

Now, we have a custom `Button.class`. How do we add it to our Page Object?

It's very simple. We need to import metalloid's `@FindBy` annotation and the Button implementation
```
import com.github.metalloid.pagefactory.FindBy;
import com.java.your.package.Button;
```

and the final code looks like this:
```
@FindBy(id = "submit")
private Button button;
```

Remember to use Metalloid's Page Factory!
```
public MyPageObject(WebDriver driver) {
    PageFactory.init(driver, this);
}
```