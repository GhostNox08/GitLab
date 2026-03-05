# Protecting the API with Authentication

In this tutorial, we will teach you how to protect your API with Authentication.

> [!Important] This guide continues from the previous ArchitectureBackendForFrontend tutorial. 
> Before proceding with the paths below, make sure you followed all the steps presented on the [BFF Implementation Tutorial](LearningPaths/ArchitectureBFFandKeycloak/ProtectingTheApi_BFF.md)

# Prerequisites

1. VsCode installed ([Windows tutorial](ide/InstallVSCodeInWindows.md), [Debian tutorial](ide/InstallVSCode-Debian.md))
2. Java and Maven configured in your development environment. [Tutorials here](https://mackcloud.mackenzie.br/gitlab/fci/learning/-/tree/main/java?ref_type=heads)
3. API implemented with simple controller (This tutorial will use the same API developed on the [MyFirstJavaRestAPI tutorial](https://mackcloud.mackenzie.br/gitlab/fci/learning/-/blob/main/LearningPaths/MyFirstJavaRestAPI.md?ref_type=heads))
4. BFF implemented with Keycloak and Redis [Tutorial](LearningPaths/ArchitectureBFFandKeycloak/ProtectingTheApi_BFF.md)
--- 

# Protecting the API

## Configuring dependencies and properties

We need the following dependencies for the protection: **Spring WebMvc** and **Spring Security Oauth2 Server**
The dependencies on your `pom.xml` will look like this:

```xml 
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webmvc</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-security-oauth2-resource-server</artifactId>
		</dependency>

		<dependency>
			<groupId>org.springframework.security</groupId>
			<artifactId>spring-security-oauth2-client</artifactId>
		</dependency>

		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webmvc</artifactId>
		</dependency>

		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-security-oauth2-resource-server-test</artifactId>
			<scope>test</scope>
		</dependency>

		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webmvc-test</artifactId>
			<scope>test</scope>
		</dependency>

		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-webmvc-test</artifactId>
			<scope>test</scope>
		</dependency>
```

You also need to configure the port and the issuer-uri of the keycloak so the API can extract the public-key and use it to validate the Jwts. Your `application.yaml` (or `application.properties`) will look like this:

```yml
server:
  port: 8082 

spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:8080/realms/BFF
```
## Creating the Security Config Class

This is our main security class. Here we teach the spring security exactly the way we want it to be.

- Create `SecurityConfig.java` inside `avatar/src/main/java/br/mackenzie/mackleaps/avatar`

- Paste the following code. 

```java
package br.mackenzie.mackleaps.avatar;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Value("${spring.security.oauth2.resourceserver.jwt.issuer-uri}")
    private String issuerUri;

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable()) // We dont use cookies here, so its unnecessary
            
            .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS)) // We dont save state, its a STATELESS server

            .authorizeHttpRequests(authorize -> authorize.anyRequest().authenticated()) // Any request must be authenticated

            .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()));

        return http.build();
    }

}
```

### Testing

Lets run a quick test to ensure the authentication is working. 

1. Start running your API 
2. Open ThunderClient extension and make a new request (you can test on your browser too)
3. Make a GET request for the endpoint
`localhost:8082/avatar`
4. If the Authentication is working, the result should be **401 Unauthorized**.

![Image01](LearningPaths/images/_protectingApi__thunderclient_401_error.png)

Now that the authentication is settled and it returned 401, lets try making it authorize our request.

> [!Caution] 
> Implement this method below on your **BFF** controller:

```java
@GetMapping("/compareTokens")
    public Map<String, String> compareTokens(@AuthenticationPrincipal OidcUser principal, 
                                    @RegisteredOAuth2AuthorizedClient("keycloak") OAuth2AuthorizedClient client) {
        return Map.of(
            "id_token", principal.getIdToken().getTokenValue(),
            "access_token", client.getAccessToken().getTokenValue()
        );
    }
```
- Reload your BFF spring-boot application

- Access the `localhost:8081/compareTokens`

When you open this endpoint on your browser or thunderclient, this is the response:

![Image02](LearningPaths/images/_protectingApi__jwts_endpoint.png)

Lets have a look on whats inside the tokens:
1. Open the [jwt.io](https://www.jwt.io) or any other JwtDecoder
2. Test both tokens

The result is a json full of data, lets analyze it below:


`ACCESS TOKEN`
```json
{
  "exp": 1771531947,
  "iat": 1771531647,
  "auth_time": 1771531265,
  "jti": "a9b5b9a3-313b-4c6c-b6b7-88a7d82a22f0",
  "iss": "http://localhost:8080/realms/bff-spring",
  "aud": "account",
  "sub": "9faf480f-4d45-4825-a095-6cd7aeea74ab",
  "typ": "Bearer",
  "azp": "bff-spring",
  "sid": "5a25d746-5962-4f64-ac89-76cf3f2005cb",
  "acr": "1",
  "allowed-origins": [
    "http://localhost:8081"
  ],
  "realm_access": {
    "roles": [
      "offline_access",
      "default-roles-bff-spring",
      "uma_authorization",
      "USER"
    ]
  },
  "resource_access": {
    "account": {
      "roles": [
        "manage-account",
        "manage-account-links",
        "view-profile"
      ]
    }
  },
  "scope": "openid email profile",
  "email_verified": false,
  "name": "user1 da silvinha",
  "preferred_username": "user",
  "given_name": "user1",
  "family_name": "da silvinha",
  "email": "user@gmail.com"
}
```
`ID_TOKEN`

```json
{
  "exp": 1771531565,
  "iat": 1771531265,
  "auth_time": 1771531265,
  "jti": "03a2a9ed-4ba2-412c-ab04-91dd35795737",
  "iss": "http://localhost:8080/realms/bff-spring",
  "aud": "bff-spring",
  "sub": "9faf480f-4d45-4825-a095-6cd7aeea74ab",
  "typ": "ID",
  "azp": "bff-spring",
  "nonce": "ASYc5x9iI8D0SeK6Bqa3T0S0NDUVpQWR2SUkaJkh_VQ",
  "sid": "5a25d746-5962-4f64-ac89-76cf3f2005cb",
  "at_hash": "7VyEBul1I6l9rwqSjCF9nA",
  "acr": "1",
  "email_verified": false,
  "name": "user1 da silvinha",
  "preferred_username": "user",
  "given_name": "user1",
  "family_name": "da silvinha",
  "email": "user@gmail.com"
}
``` 

- As you can see, both have much in common, like "exp" (expires) "sub" (UUID) and other user info. If you pay attention, the `Access token` has way more data, such as roles that we use for Authorizing the user. 
- One important property to focus is the `typ`, on the Access token it is a "**Bearer**" type, and on the ID token it is a "**ID**" type. Lets try opening our API door using both, 1 each request:

1. Open ThunderClient extension again and follow the same request we did before (GET to `localhost:8082/avatar`)
2. Select `Auth -> Bearer` and paste one of the tokens. 

`Id Token`
![Image03](LearningPaths/images/protectingApi_thunderClient_IDToken.png)

`Access token` 
![Image03](LearningPaths/images/protectingApi_thunderClient_AccessToken.png)



Both tokens worked, you should be asking yourself: "Shouldnt the ID token not unlock the API door?". Yes, it shouldnt. 
By default, our API only validates three basic things:

- **Issuer**: Did this token come from our trusted Keycloak server?

- **Signature**: Is the cryptographic signature mathematically valid? (With keycloak public key on it)

- **Expiration**: Is the token still within its valid timeframe?

Because both the Access Token and the ID Token are valid JWTs generated by the exact same Keycloak realm, they both pass these default checks. Spring Security doesn't enforce checking the typ field. It just sees a valid Keycloak signature, assumes everything is fine, and opens the door. *You can learn more about the ID token and Access token* [here](https://www.loginradius.com/blog/identity/id-token-vs-access-token)

To fix this, we need to explicitly teach our Spring Security to inspect the token's payload and reject anything that isn't strictly a Bearer token. Create the `JwtConfig.java` class below on your root folder: 

```java
package br.mackenzie.mackleaps.avatar;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.oauth2.core.DelegatingOAuth2TokenValidator;
import org.springframework.security.oauth2.core.OAuth2Error;
import org.springframework.security.oauth2.core.OAuth2TokenValidator;
import org.springframework.security.oauth2.core.OAuth2TokenValidatorResult;
import org.springframework.security.oauth2.jwt.*;

@Configuration
public class JwtConfig {

    @Value("${spring.security.oauth2.resourceserver.jwt.issuer-uri}")
    private String issuerUri;

    @Bean
    public JwtDecoder jwtDecoder() {
        NimbusJwtDecoder jwtDecoder = JwtDecoders.fromIssuerLocation(issuerUri);
        OAuth2TokenValidator<Jwt> commonValidators = JwtValidators.createDefaultWithIssuer(issuerUri);

        OAuth2TokenValidator<Jwt> tokenTypeValidator = jwt -> {
            String tokenType = jwt.getClaimAsString("typ");
            if ("Bearer".equals(tokenType)) {
                return OAuth2TokenValidatorResult.success();
            }
            return OAuth2TokenValidatorResult.failure(new OAuth2Error(
                    "invalid_token",
                    "Access Denied: The token is not valid (Not Access Token). Type: " + tokenType,
                    null
            ));
        };

        OAuth2TokenValidator<Jwt> combinedValidators = new DelegatingOAuth2TokenValidator<>(
                commonValidators,
                tokenTypeValidator
        );

        jwtDecoder.setJwtValidator(combinedValidators);
        return jwtDecoder;
    }
}
```

Lets apply it on our FilterChain.  
 Open your `SecurityConfig.java` class and make the same changes below:

```java
package br.mackenzie.mackleaps.avatar;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.oauth2.jwt.*;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Value("${spring.security.oauth2.resourceserver.jwt.issuer-uri}")
    private String issuerUri;

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http, JwtDecoder jwtDecoder) throws Exception {
        http
            .csrf(csrf -> csrf.disable()) // We dont use cookies here, so its unnecessary
            
            .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS)) // We dont save state, its a STATELESS server

            .authorizeHttpRequests(authorize -> authorize.anyRequest().authenticated()) // Any request must be authenticated

            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt
                    .decoder(jwtDecoder) // We use our new customized decoder
                ) 
            );

        return http.build();
    }

}
```
After that, if everything was set properly, your API wont accept ID tokens anymore.

--- 

## Connecting BFF And API

On this step, we finally connect our BFF requests to our API, basically the same thing we were already testing on ThunderClient, but now the BFF will take over.

First thing we have to create is our `RestClientConfig.java` configuration class, so then our BFF server can make requests to the API. Open your **`BFF`** and copy/paste the class in the paste `/config`:

```java
package br.mackenzie.mackleaps.BFF.config;

import br.mackenzie.mackleaps.BFF.component.TokenRelayInterceptor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.oauth2.client.OAuth2AuthorizedClientManager;
import org.springframework.web.client.RestClient;

@Configuration
public class RestClientConfig {

    @Bean
    public RestClient restClient(OAuth2AuthorizedClientManager authorizedClientManager) {
        
        return RestClient.builder()
            .requestInterceptor(new TokenRelayInterceptor(authorizedClientManager))
            .build();
             
    }
}
``` 

- **OAuth2AuthorizedClientManager**: This is the core Spring Security component responsible for managing our tokens.

- **TokenRelayInterceptor**: This is a custom request interceptor that acts as a middleman. Before any request actually leaves our BFF to hit the API, this interceptor asks the manager for the current valid Access Token, and inject it into the header, just like we were doing on the ThunderClient.


To implement that custom Token Interceptor, create the `TokenRelayInterceptor.java` class on the `/component` paste of your **BFF project**:

```java 
package br.mackenzie.mackleaps.BFF.component;
 
import org.springframework.http.HttpRequest;
import org.springframework.http.client.ClientHttpRequestExecution;
import org.springframework.http.client.ClientHttpRequestInterceptor;
import org.springframework.http.client.ClientHttpResponse;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.oauth2.client.OAuth2AuthorizeRequest;
import org.springframework.security.oauth2.client.OAuth2AuthorizedClient;
import org.springframework.security.oauth2.client.OAuth2AuthorizedClientManager;
import org.springframework.security.oauth2.client.authentication.OAuth2AuthenticationToken;
 
import java.io.IOException;
 
public class TokenRelayInterceptor implements ClientHttpRequestInterceptor {
 
    private final OAuth2AuthorizedClientManager authorizedClientManager;
 
    public TokenRelayInterceptor(OAuth2AuthorizedClientManager authorizedClientManager) {
        this.authorizedClientManager = authorizedClientManager;
    }
 
    @Override
    public ClientHttpResponse intercept(HttpRequest request, byte[] body, ClientHttpRequestExecution execution) throws IOException {
        // Who is calling
        Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
 
        // Is a user authenticated via OAuth2?
        if (authentication instanceof OAuth2AuthenticationToken oauthToken) {
            
            // Builds an authorization request asking the Manager for a valid token for this specific client
            OAuth2AuthorizeRequest authorizeRequest = OAuth2AuthorizeRequest
                    .withClientRegistrationId(oauthToken.getAuthorizedClientRegistrationId())
                    .principal(authentication)
                    .build();
 
            // The Manager checks if the token exists and if it hasn't expired (it automatically refreshes it if needed)
            OAuth2AuthorizedClient authorizedClient = authorizedClientManager.authorize(authorizeRequest);
 
            // If a valid token was successfully retrieved, inject it into the Authorization Header
            if (authorizedClient != null && authorizedClient.getAccessToken() != null) {
                request.getHeaders().setBearerAuth(authorizedClient.getAccessToken().getTokenValue());
            }
        }
 
        // Proceed with the original HTTP request execution
        return execution.execute(request, body);
    }
}
``` 

Now our BFF is almost ready to talk with the API. Open the **BFF** controller and make these new changes:

```java
// imports...
@RestController
public class BffController {

  private final RestClient restClient;

  public BffController(RestClient restClient) {
      this.restClient = restClient;
  }

  @GetMapping("/api")
  public String testeBackend() {

      return restClient.get()
              .uri("http://localhost:8082/avatar")
              .retrieve()
              .body(String.class);
  }
    // other methods...

}
```

### Testing

Reload both BFF/API applications, and follow the next steps:

1. Open our new controller on your browser localhost:8081/api. (If you dont have an open session, Keycloak login page should appear, make login and it will redirect you back to the /api)

2. The BFF will send our request with the `Access Token`, and if its a valid one, the API returns you the content you wanted to access. In our test, the scenario is `/api` -> `GET` -> `/avatar`.

![Image03](LearningPaths/images/protectingApi_api.png)

> [!Important] Result
> If you see this content, congratulations! Your BFF is connected to your protected API with authentication filter.
---
### Next tutorial

You finished the "Protecting Your API with Authentication tutorial", we strongly recommend you to do this next tutorial: [Protecting Your Api with Authorization](LearningPaths/ArchitectureBFFandKeycloak/ProtectingApi_Authorization.md)







