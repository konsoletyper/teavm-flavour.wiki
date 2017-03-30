# Creating route interface

The main purpose of routing library in Flavour is to provide a type-safe way to generate and parse URLs.
Thus, the first thing you have to do to start using routing is creating a **route interface**.

Let's create a simple one:

```java
@PathSet
public interface HelloRoute extends Route {
    @Path("/")
    void index();
    
    @Path("/hello/{name}")
    void hello(@PathParameter("name") String name);

    @Path("/goodbye")
    void goodbye();
}
```

Here, you can see all basic things:

* Route interface must extend `Route`.
* Route interface must be marked with `@PathSet`.
* Route interface can only define `void` methods.
* Each method must be marked with `@Path` annotation specifying path template.
* To bind parameter to template, you should use `@PathParameter` annotation.


# Creating application skeleton

Our route interface is useless until we start using it, but we don't have any views to show.
Let's create them:

```java
@BindTemplate("templates/master.html")
public class Client extends ApplicationTemplate implements HelloRoute {
    public static void main(String[] args) {
        Client client = new Client();
        new RouteBinder()
                .withDefault(HelloRoute.class, r -> r.index())
                .add(client)
                .update();

        client.bind("application-content");
    }

    @Override
    public void index() {
    }

    @Override
    public void hello(String name) {
    }

    @Override
    public void goodbye() {
    }
}
```

and corresponding template `templates/master.html`

```html
<div>
  <std:insert fragment="content"/>
</div>
```

Then create views and templates for pages:

```java
@BindTemplate("templates/index.html")
public class IndexView {
    private String name;

    public void setName(String name) {
        this.name = name;
    }
}
```

```html
<div>What's your name?</div>

<div>
  <input type="text" html:change="name"/>
  <button type="button">Hello</button>
</div>
```

```java
@BindTemplate("templates/hello.html")
public class HelloView {
    private String name;

    public HelloView(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }
}
```

```html
<div>Hello, <html:text value="name"/></div>
```

```java
@BindTemplate("templates/goodbye.html")
public class GoodbyeView {
}
```

```html
<div>Goodbye!</div>
```


# Binding URL hashes to pages

Now we want to display pages as user changes URL in address bar.
It's easy, we already have bound URLs to actions, but left these actions empty.
Notice `index`, `hello` and `goodbye` methods of `Client` class, they don't do anything.
Flavour calls these methods automatically on every URL update.
Let's make these methods to do something useful:

```java
    @Override
    public void index() {
        setView(new IndexView());
    }

    @Override
    public void hello(String name) {
        setView(new HelloView(name));
    }

    @Override
    public void goodbye() {
        setView(new GoodbyeView());
    }
```

The magic behind `setView` is simple: our base class, `ApplicationTemplate` takes objects passed to `setView`, 
creates DOM fragments from them and supplies these fragments via `content` property,
which we just displayed in `master.html`.

You can run application and append `#/`, `#/hello/anonymous` and `#/goodbye` to test our new application.
