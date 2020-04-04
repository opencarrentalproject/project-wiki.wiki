# Welcome to the Open Car Rental Wiki Page

This wiki will be used to document general information related to the development of our microservices.

## Problem & Solution

* How to convert return 404 or 400 in case of a non-existing entity or validation error?
  
  Spring Web module provides an Exception class called `ResponseStatusException`, where status can be applied. To 
  know more `ResponseStatusException` check [here](https://www.baeldung.com/spring-response-status-exception)