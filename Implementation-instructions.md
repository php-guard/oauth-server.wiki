**Client Registration**
https://tools.ietf.org/html/rfc6749#section-2

>    Before initiating the protocol, the client registers with the
>    authorization server.  The means through which the client registers
>    with the authorization server are beyond the scope of this
>    specification but typically involve end-user interaction with an HTML
>    registration form.

>    Client registration does not require a direct interaction between the
>    client and the authorization server.  When supported by the
>    authorization server, registration can rely on other means for
>    establishing trust and obtaining the required client properties
>    (e.g., redirection URI, client type).  For example, registration can
>    be accomplished using a self-issued or third-party-issued assertion,
>    or by the authorization server performing client discovery using a
>    trusted channel.

> When registering a client, the client developer SHALL:

>    o  specify the client type as described in Section 2.1,

>    o  provide its client redirection URIs as described in Section 3.1.2,

>    o  include any other information required by the authorization server
>       (e.g., application name, website, description, logo image, the
>       acceptance of legal terms).

**Client Password**
https://tools.ietf.org/html/rfc6749#section-2.3.1
>    The authorization server MUST require the use of TLS as described in
>    Section 1.6 when sending requests using password authentication.

**Use High Entropy for Secrets**
https://tools.ietf.org/html/rfc6819#section-5.1.4.2.2

>    Since this client authentication method involves a password, the
>    authorization server MUST protect any endpoint utilizing it against
>    brute force attacks.

>    When creating secrets not intended for usage by human users (e.g.,
>    client secrets or token handles), the authorization server should
>    include a reasonable level of entropy in order to mitigate the risk
>    of guessing attacks.  The token value should be >=128 bits long and
>    constructed from a cryptographically strong random or pseudo-random
>    number sequence (see [RFC4086] for best current practice) generated
>    by the authorization server.

**Authorization Endpoint**
https://tools.ietf.org/html/rfc6749#section-3.1

>    Since requests to the authorization endpoint result in user
>    authentication and the transmission of clear-text credentials (in the
>    HTTP response), the authorization server MUST require the use of TLS
>    as described in Section 1.6 when sending requests to the
>    authorization endpoint.

**Endpoint Request Confidentiality**
https://tools.ietf.org/html/rfc6749#section-3.1.2.1

>    The redirection endpoint SHOULD require the use of TLS as described
>    in Section 1.6 when the requested response type is "code" or "token",
>    or when the redirection request will result in the transmission of
>    sensitive credentials over an open network.  This specification does
>    not mandate the use of TLS because at the time of this writing,
>    requiring clients to deploy TLS is a significant hurdle for many
>    client developers.  If TLS is not available, the authorization server
>    SHOULD warn the resource owner about the insecure endpoint prior to
>    redirection (e.g., display a message during the authorization
>    request).

>    Lack of transport-layer security can have a severe impact on the
>    security of the client and the protected resources it is authorized
>    to access.  The use of transport-layer security is particularly
>    critical when the authorization process is used as a form of
>    delegated end-user authentication by the client (e.g., third-party
>    sign-in service).

**Endpoint Content**
https://tools.ietf.org/html/rfc6749#section-3.1.2.5

>    The redirection request to the client's endpoint typically results in
>    an HTML document response, processed by the user-agent.  If the HTML
>    response is served directly as the result of the redirection request,
>    any script included in the HTML document will execute with full
>    access to the redirection URI and the credentials it contains.

>    The client SHOULD NOT include any third-party scripts (e.g., third-
>    party analytics, social plug-ins, ad networks) in the redirection
>    endpoint response.  Instead, it SHOULD extract the credentials from
>    the URI and redirect the user-agent again to another endpoint without
>    exposing the credentials (in the URI or elsewhere).  If third-party
>    scripts are included, the client MUST ensure that its own scripts
>    (used to extract and remove the credentials from the URI) will
>    execute first.

**Token Endpoint**
https://tools.ietf.org/html/rfc6749#section-3.2

>    Since requests to the token endpoint result in the transmission of
>    clear-text credentials (in the HTTP request and response), the
>    authorization server MUST require the use of TLS as described in
>    Section 1.6 when sending requests to the token endpoint.

**Authorization Request and Response**
https://tools.ietf.org/html/rfc6749#section-4.3.1

>    The method through which the client obtains the resource owner
>    credentials is beyond the scope of this specification.  The client
>    MUST discard the credentials once an access token has been obtained.

**Access Token Response**
https://tools.ietf.org/html/rfc6749#section-4.3.2

>    The authorization server MUST protect endpoints utilizing the resource owner's
>    password against
>    brute force attacks (e.g., using rate-limitation or generating
>    alerts).

** Accessing Protected Resources **
https://tools.ietf.org/html/rfc6749#section-7

>    The client accesses protected resources by presenting the access
>    token to the resource server.  The resource server MUST validate the
>    access token and ensure that it has not expired and that its scope
>    covers the requested resource.  The methods used by the resource
>    server to validate the access token (as well as any error responses)
>    are beyond the scope of this specification but generally involve an
>    interaction or coordination between the resource server and the
>    authorization server.

>    The method in which the client utilizes the access token to
>    authenticate with the resource server depends on the type of access
>    token issued by the authorization server.  Typically, it involves
>    using the HTTP "Authorization" request header field [RFC2617] with an
>    authentication scheme defined by the specification of the access
>    token type used, such as [RFC6750].

** Access Token Types **
https://tools.ietf.org/html/rfc6749#section-7.1

>    The access token type provides the client with the information
>    required to successfully utilize the access token to make a protected
>    resource request (along with type-specific attributes).  The client
>    MUST NOT use an access token if it does not understand the token
>    type.

>    For example, the "bearer" token type defined in [RFC6750] is utilized
>    by simply including the access token string in the request:

>      GET /resource/1 HTTP/1.1
>      Host: example.com
>      Authorization: Bearer mF_9.B5f-4.1JqM

>    while the "mac" token type defined in [OAuth-HTTP-MAC] is utilized by
>    issuing a Message Authentication Code (MAC) key together with the
>    access token that is used to sign certain components of the HTTP
>    requests:

>      GET /resource/1 HTTP/1.1
>      Host: example.com
>      Authorization: MAC id="h480djs93hd8",
>                         nonce="274312:dj83hs9s",
>                         mac="kDZvddkndxvhGRXZhvuDjEWhGeE="

>    The above examples are provided for illustration purposes only.
>    Developers are advised to consult the [RFC6750] and [OAuth-HTTP-MAC]
>    specifications before use.

>    Each access token type definition specifies the additional attributes
>    (if any) sent to the client together with the "access_token" response
>    parameter.  It also defines the HTTP authentication method used to
>    include the access token when making a protected resource request.

** Error Response **
https://tools.ietf.org/html/rfc6749#section-7.2

>    If a resource access request fails, the resource server SHOULD inform
>    the client of the error.  While the specifics of such error responses
>    are beyond the scope of this specification, this document establishes
>    a common registry in Section 11.4 for error values to be shared among
>    OAuth token authentication schemes.

>    New authentication schemes designed primarily for OAuth token
>    authentication SHOULD define a mechanism for providing an error
>    status code to the client, in which the error values allowed are
>    registered in the error registry established by this specification.

>    Such schemes MAY limit the set of valid error codes to a subset of
>    the registered values.  If the error code is returned using a named
>    parameter, the parameter name SHOULD be "error".

>    Other schemes capable of being used for OAuth token authentication,
>    but not primarily designed for that purpose, MAY bind their error
>    values to the registry in the same manner.

>    New authentication schemes MAY choose to also specify the use of the
>    "error_description" and "error_uri" parameters to return error
>    information in a manner parallel to their usage in this
>    specification.
