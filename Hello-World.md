Intro
=====
Working with jax-rs for the last few years, I've collected several tutorials.

This one is a "hello-world" of sorts.  I am using gradle to build and deploying to tomcat for this example.  

I just want a starter project!
==============================
If you don't care about the steps and just want a sample project, you can clone from [jersey-starterkit](https://github.com/jasonray/jersey-starterkit).

I want to follow along on how to create a starter project
=========================================================
1) Make sure <a href="http://www.gradle.org/downloads">gradle</a> and <a href="http://tomcat.apache.org">tomcat</a> (or other web container) are installed.
2) Create a `build.gradle` file with jax-rs and jersey dependencies.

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