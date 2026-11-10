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


## What Is HTTP?

**HTTP (Hypertext Transfer Protocol)** is an application-layer protocol that defines how clients and servers communicate and exchange data over a network.

It follows a **request-response model**:
- A client sends an HTTP request to a server.
- The server processes the request and returns an HTTP response.

HTTP is **stateless**, meaning each request is independent. The protocol does not automatically retain information about previous requests.  
**Example:** Logging in does not automatically authenticate the next request. Cookies or Tokens are used to maintain the user's login state across requests.


## How Does HTTP Communication Work?

HTTP communication typically follows these steps:

1. The client identifies the server using its URL.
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
| Example | `GET`, `HEAD` | `GET`, `HEAD`,  `PUT`  |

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




