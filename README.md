# Custom_annotation
CampusBoot

A tiny Spring-Boot-style framework built with custom annotations and Java Reflection. No external libraries, Java 11+.

It shows that @Component, @Value, @GetMapping and friends are not magic: they are annotations that an engine reads at runtime.

Features
IoC container: creates and stores beans for classes marked @Component
Value injection: fills @Value fields from a config map (String and int)
Validation: checks @Range fields and reports violations
Routing: maps a path to a method marked @Route and invokes it
Project structure
File	Role
Component.java, Value.java, Range.java, Route.java	The four custom annotations
Container.java	scan, injectValues, getBean
Validator.java	validate(Object) returns a list of violations
Router.java	dispatch(Container, path)
GradeController.java, ReportPrinter.java, Student.java, Main.java	Starter / demo code
answers.txt	Reflection questions
Annotations
Annotation	Applies to	Elements	Purpose
@Component	Class	String value() default ""	Marks a class to be created and managed by the container
@Value	Field	String value()	Injects a config value (by key) into the field
@Range	Field	int min(), int max(), String message() default "Value out of range"	Validates that an int is within [min, max]
@Route	Method	String path() / String value()	Maps a URL path to a method

All four use @Retention(RetentionPolicy.RUNTIME) so reflection can see them.

Note on @Route: the spec names the element path(), but the starter code writes @Route("/hello"), which Java only allows for an element named value(). @Route therefore declares both (default ""), and Router accepts either @Route("/hello") or @Route(path = "/hello").

How it works
scan(Class<?>...): for each class, getAnnotation(Component.class). If present, instantiate it through the no-arg constructor and store it in a Map<String,Object>. The bean name is value(), or the simple class name with a lowercase first letter if empty. Otherwise print Skipped.
injectValues(Map): for each bean, loop over getDeclaredFields(). For fields with @Value, call setAccessible(true), convert the string to int if needed, and set(...).
Validator.validate(obj): for each @Range int field, read the value and, if it is outside [min, max], add fieldName - message (actual: value).
Router.dispatch(container, path): loop over beans and their methods, find a @Route matching the path, invoke it, and return the result. If none match, return 404 Not Found: <path>.
Build and run
bash
javac -d out *.java
java -cp out Main
Expected output
[Container] Registered: gradeController (GradeController)
[Container] Skipped: ReportPrinter (no @Component)
[Container] Injected: app.name -> GradeController.appName
[Container] Injected: app.passMark -> GradeController.passMark
--- Validation ---
VIOLATION: score - Score must be between 0 and 100 (actual: 120)
OK
VIOLATION: semester - Value out of range (actual: 15)
--- Routing ---
[Router] /hello -> Welcome to CampusBoot
[Router] /status -> Pass mark is 40
[Router] /unknown -> 404 Not Found: /unknown
CampusBoot vs Spring Boot
CampusBoot	Spring Boot
@Component	@Component / @Service / @Controller
@Value("app.name")	@Value("${app.name}")
@Range	@Min / @Max (Bean Validation)
@Route	@GetMapping / @RequestMapping

Real Spring also provides bean-to-bean dependency injection (@Autowired), automatic classpath scanning, bean lifecycle and scopes, AOP proxies, and an embedded HTTP server.

Limitations
Beans need a no-arg constructor
Only String and int are supported for @Value
Route methods take no parameters and return String
No HTTP server; dispatch is called directly
