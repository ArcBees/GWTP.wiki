# Introduction
Building web applications for multiple devices while reusing most of the business logic you already have build for your desktop application can be challenging. Adopting good development practices as well as harnessing the power of dependency injection can help you achieve that with success and efficiency. Since GWTP is all about adopting good development practices, we found that we could make your live as developers a little bit easier by adding native form factors support.

Before going any further, you may be wondering what are form factors? Form factors are permutations of your application to specific devices and/or systems. Here's a couple of examples:
* Desktop
* Web Mobile
* Tablet
* Native mobile (Phonegap)

Not only that, we could have permutations for Wordpress, Facebook and even more!

Before going deeper into form factors, it is important that you use the application controller wich is used to generate the ginjector and all the required behind the scene goodies needed to be able to use the full power of this new feature. I invite you to read [[Bootstrapping]] before going any further.

# Using FormFactors
The first thing that you need to do in order to be able to use the new FormFactor functionality is to inherits from the gwt module:
```xml
```
