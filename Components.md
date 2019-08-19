Metalloid introduces new annotation `@FindComponent` which allows to temper even a little bit more with controls.
The component is meant to be a more advanced solution prior to Controls.

If you are familiar with finding the elements with a reduced scope like this:
```
element.findElement(); //reduced scope
```

Then you're gonna love Components!

Let's start with the `Component` class which you need to extend:
```
public class Component implements SearchContext {
	private final WebDriver driver;
	private final By selector;
	
	public Component(WebDriver driver, By selector) {
		this.driver = driver;
		this.selector = selector;
	}
	
	public boolean exists() {
		try {
			element();
			return true;
		} catch (NoSuchElementException e) {
			return false;
		}
	}
	
	public WebElement findElement(By by) {
		return element().findElement(by);
	}
	
	public List<WebElement> findElements(By by) {
		return element().findElements(by);
	}
	
	protected WebElement element() {
		return driver.findElement(selector);
	}
	
	public boolean isDisplayed() {
		return exists() && element().isDisplayed();
	}
}
```

`Component.class` implements the `SearchContext` and it allows you to find the elements in reduced scope in a Page-Object manner. To make it simple, I'll use Google page as an example. Components are not really useful for Google page but it should allow me to explain how it works.

Google page has a search engine. Let's call it `SearchComponent` and let's create a class which extends `Component.class`
```
@FindBy(css = "div[jscontroller='mvYTse']")
public class SearchComponent extends Component {
	
	@FindBy(name = "q")
	public TextField input;

	public SearchComponent(WebDriver driver, By by) {
		super(driver, by);
	}
	
	public void setText(String string) {
		input.setText(string);
	}
}
```

We can now annotate the class with `@FindBy`. It means, that ALL elements inside the `SearchComponent` will have reduced scope of the search. It's like you always start with `div[jscontroller='mvYTse']`

It's the equivalent to `element.findElement` except, you can still use benefits of `PageFactory`.

The component itself is just something that shows up on multiple pages. Popup could also be a component.
In order to add a component to Page Object you just need to use `@FindComponent` annotation like this:

```
	@FindComponent
	public SearchComponent searchComponent;
```

Remember to use the correct Page Factory!

```
public MyPageObject(WebDriver driver) {
    PageFactory.init(driver, this);
}
```

