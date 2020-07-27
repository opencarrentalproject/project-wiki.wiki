# Welcome to the Open Car Rental Wiki Page

This wiki will be used to document general information related to the development of our microservices.

## Problem & Solution

* How to convert return 404 or 400 in case of a non-existing entity or validation error?
  
  Spring Web module provides an Exception class called `ResponseStatusException`, where status can be applied. To 
  know more `ResponseStatusException` check [here](https://www.baeldung.com/spring-response-status-exception)

* How to pull images from docker.pkg.github.com/opencarrentalproject docker repository?

  As a member of opencarrentalproject organization, you need a personal access token. Go your access Settings -> Developer Settings -> Personal access tokens. Here click on generate new access token and select the permission you need. Make sure to select **repo**(all options) and **read:packages**. After everything is selected click on **Generate New Token** Now you can see your new token on the screen. Make sure to copy the token to a safe place, since you can see it only once. Now you can login to docker repository with your github username and token like this.

```
docker login -u {your github user} -p {your personal access token}
docker pull docker.pkg.github.com/opencarrentalproject/authorization-service/authorization-service:latest
```

## Authorization Code Flow with PKCE(Proof Key for Code Exchange)

In order for Web/Mobile clients to communicate with their backend resource services must retrieve access_token from Authorization Service. Since these clients are public by nature authorization_code flow with client secrets is not plausible. Instead clients must use Authorization Code Flow with PKCE by sending a temporary secret code during requesting authorization to the server. 

The Authorization server saves the secret code and provides the authorization code as usual after a successful login. In order to get the access token client needs to send both authorization_code and the initially generated secret to the server. For more information about this flow can be found [here](https://oauth.net/2/pkce/)