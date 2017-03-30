# Overview

All Flavour **components** are denoted as HTML tags or attributes named like this: `<prefix>:<component-name>`.
For example:

```html
<std:foreach var="fib" in="values">
  <li>
    <html:text value="fib"/>
  </li>
</std:foreach>
```

This fragment uses `std:foreach` and `html:text` component.
All components are grouped in **component packages**, denoted by prefix.
Flavour provides the number of standard component packages:

* [std](std-component-package) &ndash; contains components that correspond to control flow statements of 
  programming languages, for example `std:foreach`, which renders its body multiple times and `std:if`,
  which renders its body if a certain condition holds.
* [attr](attr-component-package) &ndash; contains components to declare attributes with dynamically computed values.
* [event](event-component-package) &ndash; contains components to bind events to methods of the view class.
* [html](html-component-package) &ndash; contains components to work with HTML-specific DOM.

