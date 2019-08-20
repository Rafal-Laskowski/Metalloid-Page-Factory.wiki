Metalloid introduces a new selector.

If you happen to use something like this:
```
driver.findElement(By.xpath("//div[contains(text(), 'Some text')]"));
```

or

```
@FindBy(xpath = "//div[contains(text(), 'Some text')]"
private WebElement element;
```

then you don't need to use it anymore!

Instead, you can use `@FindBy` annotation with `text` selector like this:
```
@FindBy(text = "Some Text")
private Button button; //it could also be WebElement
```

Metalloid's Page Factory invokes following xpath internally:
`//*[contains(text(), '%s')]` where `%s` is the text you put in `@FindBy` annotation