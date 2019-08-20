If you don't want to use any of the features introduced in Metalloid, you can still use Selenium's annotations and `WebElement`s.

Simply use correct Page Factory to initialize the elements.
However, if you want to mix them up, using custom Controls, Components AND WebElements, you should use Metalloid's Page Factory:
```
PageFactory.init(driver, this);
```

and that's it. Metalloid calls Selenium's PageFactory internally so you still have all of the features available to you!