* What is basic access authentication?
    In the context of an HTTP transaction, basic access authentication 
  is a method for an HTTP user agent (e.g. a web browser) to provide a 
  user name and password when making a request. In basic HTTP 
  authentication, a request contains a header field in the form of 
  Authorization: Basic <credentials>, where credentials is the base64 
  encoding of id and password joined by a single colon :.

* What is JSON Web Token?
    JSON Web Token (JWT) is an open standard (RFC 7519) that defines a 
  compact and self-contained way for securely transmitting information 
  between parties as a JSON object. This information can be verified 
  and trusted because it is digitally signed. JWTs can be signed using 
  a secret (with the HMAC algorithm) or a public/private key pair 
  using RSA or ECDSA.
