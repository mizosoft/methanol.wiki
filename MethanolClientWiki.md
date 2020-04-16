# Extending the `HttpClient`

Methanol has a custom implementation of `HttpClient` that allows request decoration and dispatching
async requests as `Publisher<HttpResponse<T>>`.

## Request decoration

You can use [`Methanol`][Methanol] to decoreate outgoing requests with default properties. Think
resolving with a base `URI`, adding default HTTP headers, default timeouts, etc.

```java
Methanol client = Methanol.newBuilder()
    .userAgent("Will Smith") // Set a custom User-Agent
    .baseUri("https://api.github.com") // To resolve each request's URI against
    .defaultHeader("Accept", "application/vnd.github.v3+json") // Added to each request if not present
    .requestTimeout(Duration.ofSeconds(5)) // Default request timeout to use if not set
    .autoAcceptEncoding(true) // Transparent compression, this is true by default
    .version(Version.HTTP_2) // Then configure the client as with HttpClient.Builder
     ...
    .build();
```

You can also build from an existing `HttpClient`:

```java
HttpClient baseClient = ...
Methanol client = Methanol.newBuilder(baseClient)
    .defaultHeaders(...)
     ...
    .build();
```

### Transparent compression

Transparent compression will request a compressed response with all supported schemes
(available `BodyDecoder` providers). For example, if gzip, deflate and brotli are supported, a
request will have an `Accept-Encoding: brotli, deflate, gzip` header added. Of course, the response
will be automatically decompressed as well.

### No overwrites

Default request properties are not set in a request that already has them. For example, for a client
with default header `Accept: text/html`, a request with an `Accept: application/json` header will
remain so.

You may benefit from this, for example, in forcing the use of a specific compression scheme instead
of all supported ones (if transparent compression is enabled):

```java
MutableRequest request = MutableRequest.GET(uri)
    .header("Accept-Encoding", "gzip"); // Will force gzip only
HttpResponse<String> response = client.send(request, BodyHandlers.ofString());
```

An exception to this is that a request with a `MimeBodyPublisher` body will have it's `Content-Type`
header set, or overwritten if already there. This makes sense because a body knows about its media
type better than a containing request mistakenly setting a different one.

## MutableRequest

[`MutableRequest`][MutableRequest] is an `HttpRequest` that implements `HttpRequest.Builder` for
setting request's fields. This drops immutability in favour of more convenience when the request is
immediately used (which is typically the case):

```java
HttpResponse<String> response = client.send(MutableRequest.GET(uri), BodyHandlers.ofString());
```

Additionally, it also allows setting a relative or empty `URI` (standard `HttpRequest.Builder`
doesn't). This is useful when the request is sent over a `Methanol` client with a base `URI` against
which the relative one is resolved.

If you still want immutability, you can use `MutableRequest::build` for getting an immutable
`HttpRequest` snapshot.

## `Publisher<HttpResponse<T>>`

For a truly reactive experience, one might want to dispatch an async request as a
`Publisher<HttpResponse<T>>`:

```java
Methanol client = Methanol.newBuilder()
    .baseUri("https://api.github.com")
    .build();
Publisher<HttpResponse<String>> publisher =
    client.exchange(MutableRequest.GET("/users/trovalds"), BodyHandlers.ofString());

publisher.subscribe(new Subscriber<>() {
  @Override public void onSubscribe(Subscription subscription) {
    subscription.request(Long.MAX_VALUE);
  }

  @Override public void onNext(HttpResponse<String> response) {
    System.out.println("Response arrived: " + response.statusCode());
    System.out.println(response.body());
  }

  @Override public void onError(Throwable throwable) {
    throwable.printStackTrace();
  }

  @Override public void onComplete() {}
});
```

Here, the publisher acts as a `Mono` source which publishes the response when requested then
completes the subscriber either normally if successful, or exceptionally if the request fails.

### Push promises

You can also retrieve a `Publisher<HttpResponse<T>>` that publishes resources pushed by the server
in addition to the main response (only works with HTTP/2). Use with a reactive-streams library for
better control of the stream:

```java
Methanol client = Methanol.create(); // default version is HTTP_2
MutableRequest request = MutableRequest.GET("https://http2.golang.org/serverpush");
Publisher<HttpResponse<Path>> publisher =
    client.exchange(
        request,
        BodyHandlers.ofFile(Path.of("index.html")),
        promise -> {
          // Save to a file having the name of the pushed resource
          Path path = Path.of(promise.uri().getPath());
          return BodyHandlers.ofFile(path.getName(path.getNameCount() - 1));
        });
JdkFlowAdapter.flowPublisherToFlux(publisher)
    .filter(res -> res.statusCode() == 200)
    .map(HttpResponse::body)
    .subscribe(System.out::println);
```

The function passed to `exchange(...)` must return a `BodyHandler<T>` for handling the pushed
response. It may return `null` to reject the push promise entirely.

[Methanol]: https://mizosoft.github.io/methanol/1.x/doc/methanol/com/github/mizosoft/methanol/Methanol.html
[MutableRequest]: https://mizosoft.github.io/methanol/1.x/doc/methanol/com/github/mizosoft/methanol/MutableRequest.html
