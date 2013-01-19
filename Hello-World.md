Intro
=====
Working with jax-rs for the last few years, I've collected several tutorials.

This one is a "hello-world" of sorts.  I am using gradle to build and deploying to tomcat for this example.  

I just want a starter project!
==============================
If you don't care about the steps and just want a sample project, you can clone from [jersey-starterkit](https://github.com/jasonray/jersey-starterkit).

I want to follow along on how to create a starter project
=========================================================
Prereq's
--------
Make sure <a href="http://www.gradle.org/downloads">gradle</a> and <a href="http://tomcat.apache.org">tomcat</a> (or other web container) are installed.

Specify dependencies
-------------------
Create a `build.gradle` file with jax-rs and jersey dependencies.

If you are using eclipse, the eclipse plugin allow you to run `gradle eclipseClasspath` to build out the classpath with dependencies.

```
apply plugin: 'java'
apply plugin: 'eclipse'
apply plugin: 'war'

repositories {
    mavenCentral()
}

dependencies {
	compile "javax.ws.rs:jsr311-api:1.1.1"

	compile 'com.sun.jersey:jersey-server:1.13'
	compile 'com.sun.jersey:jersey-core:1.13'
	compile 'com.sun.jersey:jersey-servlet:1.13'

	testCompile "junit:junit-dep:4.10"
}
```

Create project and import dependencies
--------------------------------------
Create an empty project.

If you are using eclipse, you can pull dependencies and import into the classpath by running
`gradle jar eclipseClasspath`

Create resource class
---------------------
The resource class is your actual endpoint for your webservice.  If you are following a REST / Resource Oriented Architecture (ROA) approach, this is likely a "thing"/noun in your system, such as a customer, order, etc.  I typically name this something like "CustomerResource" with methods like "getCustomers" or "getCustomer" or "updateCustomer".

For this demo, we will use the obligatory hello world.

Create a new class that represents your resource.  On this class add the [@Path](http://jersey.java.net/nonav/documentation/latest/jax-rs.html#d4e104) attribute.  This attribute take a single value that represents the path to access this resource.

Note: if you are unable to resolve the javax.ws.rs.Path import it is likely that you have not yet pulled in the dependencies using gradle from earlier.

```
import javax.ws.rs.Path;

@Path("hello")
public class HelloWorldResource {
}
```

Now that we have the resource class, lets add a web service / resource method.  For this, we will create a method of "sayHello" accessible when we invoke "/hello".

```
@GET
public String sayhello() {
   return "hello";
}
```

We can also specify the media type of the result using the [@Produces](http://jersey.java.net/nonav/documentation/latest/jax-rs.html#d4e144) attribute:
```
@GET
@Produces(MediaType.TEXT_PLAIN)
public String sayhello() {
   return "hello";
}
```

