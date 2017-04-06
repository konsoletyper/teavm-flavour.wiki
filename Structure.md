Flavour framework consists of the set of libraries which are designed to be used together.
However, you may want to use them separately, and Flavour allows that.
Let's look at components of which Flavour consists:

* **UI**
  * **Template engine** (artifactId: teavm-flavour-templates).
    Allows to build complex HTML UI using templates bound to view objects.
    Provides component model which allows to create custom components and bind them to HTML templates.
  * **Routing** (artifactId: teavm-flavour-routing).
    Allows to generate and parse URL hashes.
  * **Widgets** (artifactId: teavm-flavour-widgets).
    Convenience library that combines templates and routing,
    provides facade API for typical use-cases,
    provides advanced components for building UI and form validation.
* **REST client** (artifactId: teavm-flavour-rest).
  Allows to make AJAX queries via JAX-RS compatible API.
  * **JSON** (artifactId: teavm-flavour-json).
    Provides serializer and deserializer of Java objects to and from JSON.
    Compatible with Jackson annotations.