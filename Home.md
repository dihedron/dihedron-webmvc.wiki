# WebMVC at a glance
WebMVC is a lightweight MVC framework for the development of web applications.
Developing web applications based on WebMVC is as easy as:
1. creating a standard WAR file, 
2. adding the main jar to your WEB-INF/lib directory, 
3. possibly adding the .TLD file to your tag file descriptors, 
4. adding a few configuration parameters to your web.xml (most of them have intelligent defaults)
5. start coding your business logic and your JSPs.
The framework provides all the necessary plumbing for connecting your forms and AJAX-based actions to server side business logic.
 
## Going a bit deeper
More specifically, you code the business logic as plain Java objects, and then you annotate any method that you want to expose to your clients with the @Invocable annotation: the framework will automatically discover your methods and expose them to web clients. Parameter marshalling and unmarshalling, parameter validation (according to JSR-101), and automatic state handling is managed for you.

WebMVC does **not** use any Java Reflection at runtime: most of the magic happens at startup time, when the application controller (which you should define in your web.xml) scans the classpath looking for annotated business methods, and wraps them in generated proxy classes whose purpose is that of marshalling/unmarshalling and validating parameters, storing results into the variuos scopes, checking method results, and dispatching control to the appropriate renderer class. These proxy classes are then compiled and loaded into the classloader, so they are readily available at runtime; moreover all requst-related status is held in thread local storage, so all the proxies are re-entrant and there is no overhead due to object instantiation at runtime. 

As you start coding, you will see that WebMVC actions look like Struts2 actions, but WebMVC is a brand new framework, so it can leverage newer, better technologies: you don't need to define backing beans or action properties, all the input/output occurs through method parameters, and these values are even validated at runtime through annotations, so you have everything in one place. Besides, it needs no XML configuration apart from what you specify in the web.xml, and even that is kept to the minimum. Bend it to your needs via its many configuration parmeters if you really need to, otherwise just accept the defaults and start coding in 2 minutes!

WebMVC supports interceptors just the way Struts2 does and it's easy to register one's own, should you want to have code that is executed around your business logic in a consistent or reusable way.

Last but not least, WebMVC provides pluggable support for multiple renderers: if you don't want your output to be rendered via a JSP, you can declare you want it to be written out via one of the many supported renderers directly in the business method's annotation. There is one gfor JSON, one for XML, one for plain text: coding for AJAX has never been easier.
