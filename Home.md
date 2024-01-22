# Baigan configuration

![Build Status](https://github.com/zalando-stups/baigan-config/workflows/build/badge.svg)
[![Maven Central](https://img.shields.io/maven-central/v/org.zalando/baigan-config.svg)](https://maven-badges.herokuapp.com/maven-central/org.zalando/baigan-config)

Baigan configuration is an easy-to-use configuration framework for [Spring](https://spring.io/) based applications.

What makes Baigan a rockstar configuration framework ?

* *Simple*: Using Baigan configurations is as simple as annotating a Java interface.
* *Extensible*: Extend configurations, create rules, define types that suit you.
* *Flexible*: Baigan is a client library that can read configurations from multiple repositories:
	* Filesystem
	* AWS S3

**Pushing configuration to repositories**

This step depends on the chosen repository.

**_Filesystem_**

Save a file named express-feature.json with the content above anywhere on the filesystem and bundle it as part of your application. To use it just specify the classpath in the constructor.

**_AWS S3*_*

Save a file named express-feature.json with the content above and upload it to any S3 bucket. To use it just provide the bucket name and the object key.