This package includes following directives:

* [foreach](#foreach)
* [if](#if)
* [choose](#choose)
* [insert](#insert)


# foreach

Syntax:

```html
<std:foreach var="variableName" index="variableName" in="expression">
  <!-- body -->
</std:foreach>
```

Where:

* `var="variableName"` variable that can be used in expressions inside body. 
  This variable takes value of collection's item for each occurrence of body.
* `index="variableName"` is an optional attribute which specifies name of variable
  which takes index of current item.
* `in="expression"` is an expression of `Iterable<T>` or `T[]` type. 
* `<!-- body -->` is an HTML fragment which will be repeated for each item of collection.
  
Example:

```html
<table>
  <thead>
    <tr>
      <th>#</th>
      <th>First name</th>
      <th>Last name</th>
      <th>Salary</th>
    </tr>
  </thead>
  <tbody>
    <std:foreach index="index" var="employee" in="employees">
      <tr>
        <td><html:text value="index"/></td>
        <td><html:text value="employee.firstName"/></td>
        <td><html:text value="employee.lastName"/></td>
        <td>$<html:text value="employee.salary"/></td>
      </tr>
    </std:foreach>
  </tbody>
</table>
```


# if

Syntax

```html
<std:if condition="expression">
  <!-- body -->
</std:if>
```

Where:

* `condition="expression"` boolean expression that specifies whether to show body of the component.
* `<!-- body -->` is an HTML fragment which will be rendered if condition holds.

Example:

```html
<std:if condition="employees.empty">
  There are no employees found in the database
</std:if>
```


# choose

Renders one of the specified fragments depending on given condition.

Syntax:

```
<std:choose>
  
</std:choose>
```

Where:

Example:


# insert

Embeds one page into another.

Syntax:

```html
<std:insert fragment="expression"/>
```

Where:

* `fragment="expression"` which page to insert.

Example:

```html
<p>Choose which function to show</p>
<ul>
  <li>
    <button type="button" event:click="showFibonacci()">Fibonacci</button>
  </li>
  <li>
    <button type="button" event:click="showPrime()">Prime number</button>
  </li>
</ul>
<div>
  <std:insert fragment="function"/>
</div>
```

```java
@BindTemplate('functions.html')
class FunctionsView {
    private Object function;
    
    public Object getFunction() {
        return function;
    }
    
    public void showFibonacci() {
        function = new Fibonacci();
    }
    
    public void showPrime() {
        function = new PrimeNumbers();
    }
}
```

