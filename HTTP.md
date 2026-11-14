# HTTP Fundamentals

This section covers the fundamental concepts of HTTP (Hypertext Transfer Protocol), the application-layer protocol used for communication between clients and servers.

Understanding HTTP is essential for backend developers because Web APIs rely on it to exchange data.

---

### HTTP Basics
- [What Is HTTP?](#what-is-http)
- [How Does HTTP Communication Work?](#how-does-http-communication-work)
- [What Is the Difference Between HTTP and HTTPS?](#what-is-the-difference-between-http-and-https)

### URLs and Query Parameters
- [What Is a URL?](#what-is-a-url)
- [What Is the Difference Between Path Parameters and Query Parameters?](#what-is-the-difference-between-path-parameters-and-query-parameters)
- [What Is URL Encoding and Decoding?](#what-is-url-encoding-and-decoding)

### HTTP Requests and Responses
- [What Is an HTTP Request?](#what-is-an-http-request)
- [What Is an HTTP Response?](#what-is-an-http-response)
- [What Are HTTP Methods?](#what-are-http-methods)
- [What Are Safe and Idempotent HTTP Methods?](#what-are-safe-and-idempotent-http-methods)
- [What Are HTTP Status Codes?](#what-are-http-status-codes)

### HTTP Headers
- [What Are HTTP Headers?](#what-are-http-headers)
- [What Is the Difference Between Request Headers and Response Headers?](#what-is-the-difference-between-request-headers-and-response-headers)
- [What Is the Difference Between Content-Type and Accept?](#what-is-the-difference-between-content-type-and-accept)


### HTTP Authentication
- [What Is HTTP Authentication?](#what-is-http-authentication)
- [What Is the Authorization Header?](#what-is-the-authorization-header)
- [What Is the WWW-Authenticate Header?](#what-is-the-www-authenticate-header)
- [How Does the HTTP Authentication Challenge-Response Mechanism Work?](#how-does-the-http-authentication-challenge-response-mechanism-work)
- [What Is the Difference Between Basic and Bearer Authentication?](#what-is-the-difference-between-basic-and-bearer-authentication)


### CORS (Cross-Origin Resource Sharing)
- [What Is the Same-Origin Policy?](#what-is-the-same-origin-policy)
- [What Is CORS?](#what-is-cors)
- [What Is a Preflight Request?](#what-is-a-preflight-request)
- [What Are the Common CORS Response Headers?](#what-are-the-common-cors-response-headers)
- [How Does CORS Work?](#how-does-cors-work)
- [Important CORS Note](#important-cors-note)

 

## What Is HTTP?

**HTTP (Hypertext Transfer Protocol)** is an application-layer protocol that defines how clients and servers communicate and exchange data over a network.

It follows a **request-response model**:
- A client sends an HTTP request to a server.
- The server processes the request and returns an HTTP response.

HTTP is **stateless**, meaning each request is independent. The protocol does not automatically retain information about previous requests.  
**Example:** Logging in does not automatically authenticate the next request. Cookies or tokens can be used to maintain the user's authentication state across requests.


## How Does HTTP Communication Work?

HTTP communication typically follows these steps:

1. The client uses the URL to identify the target server and determine where to send the HTTP request.
2. The client establishes or reuses a connection with the server.
3. The client sends an HTTP request.
4. The server receives and processes the request.
5. The server sends an HTTP response.
6. The connection may be reused or closed, depending on the HTTP version and connection settings.

**Example:**
A browser sends a GET request to retrieve a user's information from a Web API.   
The server processes the request and returns the user data in JSON format.

##  What Is the Difference Between HTTP and HTTPS?

**HTTP (Hypertext Transfer Protocol)** is an application-layer protocol used for communication between clients and servers.

**HTTPS (HTTP Secure)** is HTTP communication secured using TLS (Transport Layer Security).

| HTTP | HTTPS |
|---|---|
| Communication is not encrypted by HTTP itself. | Communication is encrypted using TLS. |
| Commonly uses port 80. | Commonly uses port 443. |

**Important Note:**

HTTPS protects data while it is transmitted between the client and server. It does not automatically protect data stored on either side.  
**Example:** HTTPS encrypts your password while sending it to the server. However, if the server stores the password as plain text, HTTPS does not protect it if the database is compromised.



## What Is a URL?

A **URL (Uniform Resource Locator)** is an address used to identify and locate a resource on a network.

### What Are the Components of a URL?

A URL typically consists of the following components:

```text
https://api.example.com:443/api/products/10?includeDetails=true#reviews
```

| Component | Example | Description |
|---|---|---|
| Scheme | `https` | Defines the protocol used to access the resource. |
| Host | `api.example.com` | Identifies the server. |
| Port | `443` | Specifies the server port. |
| Path | `/api/products/10` | Identifies the resource or endpoint. |
| Query String | `?includeDetails=true` | Provides additional parameters. |
| Fragment | `#reviews` | Identifies a section within the resource. |

**Note:** The default ports for HTTP and HTTPS are 80 and 443, respectively, so they are commonly omitted from URLs.


## What Is the Difference Between Path Parameters and Query Parameters?

Both are used to pass information through a URL, but they serve different purposes.
| Path Parameters | Query Parameters |
| --- | --- |
| Values embedded in the URL path, typically used to identify a resource or a specific part of a resource hierarchy. | Values appended to the URL to provide additional criteria or options for filtering, sorting, searching, pagination, or customizing a request. |
| Usually part of the URL path. | Appear after `?` in the URL. |
| Example: `/products/10` | Example: `/products?page=1&size=10` |


**Example:**

```http
GET /api/products/10?includeDetails=true&page=1
```

- Path: `/api/products/10`
- Query String: `?includeDetails=true&page=1`
- Path Parameter: `10`
- Query Parameters: `includeDetails` and `page`


## What Is URL Encoding and Decoding?

**URL Encoding** converts characters into a format that can safely be used within a URL.

Characters that are not allowed or have special meaning in a URL may be represented using percent-encoding.

**Example:**

```text
Original:  search=web api
Encoded:   search=web%20api
```

**URL Decoding** converts percent-encoded characters back to their original representation.


## What Is an HTTP Request?

An **HTTP Request** is a message sent by a client to a server to perform an operation or retrieve a resource.

In HTTP/1.1, an HTTP request consists of:

- **Request Line:** Contains the HTTP method, request target, and HTTP version.
- **Headers:** Provide additional information about the request.
- **Body (Optional):** Contains data sent to the server, commonly with POST, PUT, and PATCH requests.

**Example:**

```http
POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json
Accept: application/json

{
  "name": "Mohamed",
  "email": "mohamed@example.com"
}
```

**Note:** HTTP/2 and HTTP/3 use binary framing and pseudo-headers instead of the HTTP/1.1 textual request-line format.



## What Is an HTTP Response?

An **HTTP Response** is a message sent by the server to the client after processing an HTTP request.

In HTTP/1.1, an HTTP response consists of:

- **Status Line:** Contains the HTTP version, status code, and reason phrase.
- **Headers:** Provide additional information about the response.
- **Body (Optional):** Contains the returned data, such as JSON, HTML, or other content.

**Example:**

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/users/1

{
  "id": 1,
  "name": "Mohamed",
  "email": "mohamed@example.com"
}
```

**Note:** HTTP/2 and HTTP/3 do not use the HTTP/1.1 textual status-line format. The status code is represented using the `:status` pseudo-header.



## What Are HTTP Methods?

HTTP methods define the desired action to be performed on a resource.

### Common HTTP methods include:

| Method | Purpose | Request Body | Typical Use |
|---|---|---|---|
| `GET` | Retrieve a resource. | No, typically | Get user details. |
| `POST` | Submit data to the server, often creating a resource or triggering an operation. | Yes, typically | Create a user. |
| `PUT` | Create or replace a resource at a specific URI. | Yes, typically | Replace user details. |
| `PATCH` | Apply partial modifications to a resource. | Yes, typically | Update a user's email. |
| `DELETE` | Delete a resource. | Not typically | Delete a user. |


### Additional HTTP Methods

| Method | Purpose | Typical Use |
| --- | --- | --- |
| `HEAD` | Retrieve response headers without the response body. | Check resource metadata. |
| `OPTIONS` | Describe the communication options supported by a resource. | Discover supported methods; CORS Preflight. |

### Important Notes

- `PUT` replaces the target resource's representation, while `PATCH` applies partial modifications.
- `POST` is not necessarily used only for creating resources; it can also trigger operations.
  - Creating a resource: Sending a POST request to create a new user.
  - Triggering an operation: Sending a POST request to process a payment, send an email, or generate a report.
    **Example:**
     ```http
     POST /users/123/reset-password
     ```


## What Are Safe and Idempotent HTTP Methods?

HTTP methods have two important properties: safety and idempotency.


| Property | Safe | Idempotent |
| --- | --- | --- |
| Definition | A method that **does not request any changes to the server's state**. | A method that **produces the same intended result, even if the request is sent multiple times**. |
| Example | `GET`, `HEAD`, `OPTIONS`, `TRACE` | `GET`, `HEAD`, `OPTIONS`, `TRACE`, `PUT`,`DELETE` |

### Important Note

- Safe methods are also idempotent.
- `PUT` is idempotent because repeating the same request produces the same intended resource state.
- `DELETE` is idempotent because deleting a resource multiple times has the same intended effect as deleting it once, even if subsequent responses differ.
- `POST` is not generally idempotent.
- `PATCH` is not necessarily idempotent; it depends on the operation being performed.
    - **Non-Idempotent `PATCH`**: Increasing a user's age by 1. Repeating the same request increases the age each time.
    - **Idempotent `PATCH`**: Setting a user's age to 30. Repeating the same request keeps the age at 30.

## What Are HTTP Status Codes?

HTTP status codes are three-digit numbers returned by the server to indicate the result of processing a request.

They are grouped into five categories:

| Category | Name | Description |
|---|---|---|
| `1xx` | Informational | The request was received, and processing continues. |
| `2xx` | Successful | The request was successfully received and accepted or processed. |
| `3xx` | Redirection | Further action is required to complete the request. |
| `4xx` | Client Error | The server cannot or will not process the request due to a client-side error. |
| `5xx` | Server Error | The server failed to fulfill a valid request due to a server-side error. |


**For more details:** [HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)


## What Are HTTP Headers?

HTTP headers provide additional information about an HTTP request or response.

They consist of name-value pairs and are used for purposes such as:

- Content negotiation.
- Authentication.
- Caching.
- Cookies.
- Communication metadata.

**Examples:**

```http
Content-Type: application/json
Accept: application/json
Authorization: Bearer <token>
Cache-Control: no-cache
```

## What Is the Difference Between Request Headers and Response Headers?

| Request Headers                                                                    | Response Headers                                                                 |
| ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| **Sent by the client** to provide information about the request or client preferences. | **Sent by the server** to provide information about the response or server behavior. |
| Examples: `Accept`, `Authorization`, `Content-Type`, `User-Agent`.                 | Examples: `Content-Type`, `Cache-Control`, `Set-Cookie`, `Location`.             |  

**Important Note:**  
Some headers, such as `Content-Type` and `Cache-Control` , can appear in both requests and responses, depending on their purpose.



## What Is the Difference Between Content-Type and Accept?

Both headers are related to content negotiation, but they serve different purposes.

| Header | Purpose | Example |
|---|---|---|
| `Content-Type` | Specifies the media type of the representation in the current message body. | `application/json` |
| `Accept` | Specifies the media types the client is willing to receive in the response. | `application/json` |


### Example:

A client sends JSON data and requests a JSON response:

```http
POST /api/users HTTP/1.1
Content-Type: application/json
Accept: application/json

{
  "name": "Mohamed"
}
```

- `Content-Type`: The request body is JSON.
- `Accept`: The client expects a JSON response.


## What Is HTTP Authentication?

**HTTP Authentication** is a mechanism that allows a server to challenge a client for authentication credentials before granting access to a protected resource.

HTTP defines headers that support authentication.



## What Is the Authorization Header?

The `Authorization` request header carries authentication credentials from the client to the server.

**Example:**

```http
GET /api/profile HTTP/1.1
Host: example.com
Authorization: Bearer <access-token>
```


## What Is the WWW-Authenticate Header?

The `WWW-Authenticate` response header is sent by the server to indicate the authentication scheme required to access a protected resource.

**Example:**

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Basic realm="Restricted Area"
```



## How Does the HTTP Authentication Challenge-Response Mechanism Work?

A typical HTTP authentication challenge-response flow works as follows:

1. The client requests a protected resource without valid credentials.
2. The server responds with `401 Unauthorized` and a `WWW-Authenticate` header.
3. The client retries the request with the required credentials using the `Authorization` header.
4. The server validates the credentials and returns the requested resource if authentication succeeds.
### Example: Browser-Based Basic Authentication

Suppose you open a protected page in your browser that requires Basic Authentication.

The process works as follows:

1. **Initial Request:** The browser sends an HTTP request to the server without authentication credentials.
2. **Server Challenge:** The server responds with `401 Unauthorized` and specifies Basic Authentication using the `WWW-Authenticate` header.  
   ```http
   HTTP/1.1 401 Unauthorized
   WWW-Authenticate: Basic realm="Restricted Area"
   ```
3. **Client Response:** The browser recognizes the authentication challenge and may display a username and password prompt. After the user enters their credentials, the browser sends another request with the `Authorization` header.  
   ```http
   GET /protected HTTP/1.1
   Host: example.com
   Authorization: Basic <credentials>
   ```
4. **Authentication:** The server validates the credentials. If they are valid, it returns the requested resource.

### Important Note:

Not all authentication schemes follow this exact flow. For example, with Bearer authentication, the client commonly obtains an access token through a separate authentication process and then sends it in the Authorization header with subsequent requests.


## What Is the Difference Between Basic and Bearer Authentication?

| Basic Authentication | Bearer Authentication |
|---|---|
| Uses a username and password. | Uses a bearer token. |
| Credentials are encoded using Base64. | The token is sent as the credential. |
| Requires HTTPS to protect credentials in transit. | Requires HTTPS to protect the token in transit. |
| Example: `Authorization: Basic <credentials>` | Example: `Authorization: Bearer <token>` |

**Important Notes:**

- Base64 is an encoding mechanism, not encryption.
  - **Encoding:**Converts data from one format to another to make it easier to store, process, or transmit. It does not provide security.
  - **Encryption:** Converts data into an unreadable format to protect its confidentiality. It requires the correct key to decrypt the data.  
  - **Key difference:** Encoding is for data representation and compatibility, while encryption is for security and confidentiality.
- Bearer tokens are commonly used with JWT, but a bearer token is not necessarily a JWT.




## What Is the Same-Origin Policy?

The **Same-Origin Policy (SOP)** is a browser security mechanism that restricts how documents and scripts from one origin can interact with resources from another origin.

Two URLs have the same origin only if they share the same:

- **Scheme (Protocol):** `http` or `https`.
- **Host:** Domain name or IP address.
- **Port:** Such as `80`, `443`, or `3000`.

**Example:**

```text
https://example.com
https://api.example.com
```

These URLs have different origins because their hosts are different.


## What Is CORS?

**CORS (Cross-Origin Resource Sharing)** is a browser-enforced security mechanism that allows a server to specify which origins are permitted to access its resources from browser-based applications using **HTTP CORS response headers**.


### Example

Suppose you have two applications:

- Frontend: `http://localhost:3000`
- Backend (.NET API): `http://localhost:5000`

The frontend wants to send an HTTP request to the backend API.

Since they use different ports (`3000` and `5000`), they have different origins. Therefore, the browser applies CORS rules to determine whether the frontend is allowed to access the backend's response.

The backend can allow the frontend by returning this HTTP response header:

```http
Access-Control-Allow-Origin: http://localhost:3000
```

This tells the browser that the frontend running at `http://localhost:3000` is allowed to access the response.

### Important Notes
- CORS is not an authentication or authorization mechanism
- Requests made by tools such as Postman or server-side applications (such as .NET applications) are not restricted by browser CORS enforcement.



## What Is a Preflight Request?

A **Preflight Request** is an HTTP `OPTIONS` request sent by the browser before certain cross-origin requests **to check whether the server allows the requested method and headers**.

**Important:** Not all cross-origin requests trigger a preflight request. Simple requests can be sent without a preflight request.

**Example:**

```http
OPTIONS /api/users HTTP/1.1
Origin: https://frontend.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: content-type, authorization
```

The server may respond:

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://frontend.example.com
Access-Control-Allow-Methods: GET, POST, PUT
Access-Control-Allow-Headers: Content-Type, Authorization
```

### Important Note:
A successful preflight only means that the browser is allowed to send the actual request.   
The actual request may still fail due to authentication, authorization, validation, or server errors.


## What Are the Common CORS Response Headers?

| Header | Purpose |
| --- | --- |
| `Access-Control-Allow-Origin` | Specifies which origin is allowed to access the resource. |
| `Access-Control-Allow-Methods` | Specifies the allowed HTTP methods. |
| `Access-Control-Allow-Headers` | Specifies the allowed request headers. |
| `Access-Control-Allow-Credentials` | Indicates whether credentials can be included in cross-origin requests. |
| `Access-Control-Expose-Headers` | Specifies which response headers are accessible to browser JavaScript. |
| `Access-Control-Max-Age` | Specifies how long the browser can cache the preflight response. |

### Important Preflight Request Headers

These are request headers sent by the browser during a preflight request:

| Header | Purpose |
| --- | --- |
| `Access-Control-Request-Method` | Indicates the HTTP method the browser wants to use in the actual request. |
| `Access-Control-Request-Headers` | Indicates the headers the browser wants to include in the actual request. |
| `Origin` | Identifies the origin making the cross-origin request. |


## How Does CORS Work?

CORS allows a server to specify which cross-origin requests a browser may allow through response headers.

For certain cross-origin requests, the browser first sends a Preflight Request (OPTIONS) to check whether the actual request is permitted.



**The Backend defines the CORS policy**, while the **Browser enforces it by checking the CORS response headers**.

For example, in ASP.NET Core:

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowFrontend", policy =>
    {
        policy.WithOrigins("http://localhost:3000")
              .AllowAnyHeader()
              .AllowAnyMethod();
    });
});
```

### Request Flow:

For certain cross-origin requests, the browser performs the following steps:

1. **Preflight Request (OPTIONS)**: If the cross-origin request requires preflight, the browser first sends an OPTIONS request to ask the server whether the actual request is allowed.
2. **Preflight Response**: The server responds with CORS headers indicating whether the requested method and headers are permitted.
3. **Actual Request**: If the preflight check succeeds, the browser sends the actual request.
4. **Actual Response**: The server processes the request and returns the response with the appropriate CORS headers. The browser checks these headers before allowing JavaScript to read the response.




## Important CORS Note:
### When credentials are allowed, the server must specify an explicit allowed origin.`Access-Control-Allow-Origin: *` cannot be used with credentialed CORS requests.

When a frontend sends credentials (such as cookies) with a cross-origin request, the server must specify the exact allowed origin.

The server cannot use `*` (wildcard) with credentialed CORS requests.

Example:

Suppose you have:

- Frontend: `http://localhost:3000`
- Backend: `http://localhost:5000`

The frontend sends a request with cookies:


```javascript
fetch("http://localhost:5000/api/profile", {
    credentials: "include"
});
```

The backend must return these headers:

```http
Access-Control-Allow-Origin: http://localhost:3000
Access-Control-Allow-Credentials: true
```

Incorrect configuration:


```http
Access-Control-Allow-Origin: *
Access-Control-Allow-Credentials: true
```

The browser rejects this CORS response because wildcard origins cannot be used with credentials.   
**Key Point:** When allowing credentials, always specify an explicit origin instead of using `*`.




