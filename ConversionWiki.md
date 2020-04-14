# High-level HTTP

At it's core, HTTP is all about exchanging data. To the protocol however, data is basically a
sequence of bytes put together. What really matters is what these bytes mean to your application,
and how it's willing to process them. It is often the case that an HTTP body is mappable to or from
a higher-level entity that your code understands.

## Object conversion

`HttpResponse<T>` understands this clearly. It associates the response with the high-level
object your application really wants. However, available `BodyHandlers` are not really that
high-level. Implementing your own can be a tiring and repetitive process, not to mention choosing
the correct handler for each response (e.g. `JsonHandler` for `application/json` or
`ProtobufHandler` for `application/x-protobuf`). Methanol does all that for you! All you need is to
give it a `Class` for your desired type (assuming you have the correct dependencies
[installed](ConversionWiki.md#installation)):

```java
final Methanol client = Methanol.newBuilder()
    .baseUri("https://api.github.com")
     ...
    .build();

GitHubUser getUser(String name) throws IOException, InterruptedException {
  var request = MutableRequest.GET("/users/" + name);
      .header("Accept", "application/json");
  HttpResponse<GitHubUser> response =
      client.send(request, MoreBodyHandlers.ofObject(GitHubUser.class));
  if (response != response.statusCode())) {
    throw new IOException("failed response: " + response.statusCode());
  }
  return response.body();
}

static class GitHubUser {
  String login;
  long id;
  String bio;
  // other fields omitted
}
```

Or give it a [`TypeRef`][TypeRef] if you wanna get fancier with generics:

```java
List<GitHubUser> getFollowers(String userName) throws IOException, InterruptedException {
  var request = MutableRequest.GET("/users/" + userName + "/followers")
      .header("Accept", "application/json");
  HttpResponse<List<GitHubUser>> response =
      client.send(request, MoreBodyHandlers.ofObject(new TypeRef<List<GitHubUser>>() {}));
  if (response != response.statusCode())) {
    throw new IOException("failed response: " + response.statusCode());
  }
  return response.body();
}
```

Also works with requests:

```java
static final MediaType APPLICATION_JSON = MediaType.of("application", "json");

String renderMarkdown(RenderRequest renderRequest) throws IOException, InterruptedException {
  // No need to set Content-Type if using Methanol client!
  var request = MutableRequest.POST(
      "/markdown", MoreBodyPublishers.ofObject(renderRequest, APPLICATION_JSON));
  HttpResponse<String> response = client.send(request, BodyHandlers.ofString());
  if (response != response.statusCode())) {
    throw new IOException("failed response: " + response.statusCode());
  }
  return response.body();
}

static class RenderRequest {
  String text, mode, context;
}
```

## BodyAdapter

[`BodyAdapter`][BodyAdapter] is the driver for this automatic object conversion mechanism. It's two
specialized subtypes, [`Encoder`][Encoder] and [`Decoder`][Decoder], act as factories for `BodyPublisher`
and `BodySubscriber` respectively. Given a `TypeRef<T>` and an optional `MediaType`, a `Decoder`
returns a `BodySubscriber<T>` responsible for converting the response body into a `T`. Similarly,
given an `Object` and optionally a `MediaType`, an `Encoder` returns a `BodyPublisher` that streams
that object's serialized form.

### Installation

You add support for schemes and object types by installing matching `Decoder` and `Encoder`
adapters. Methanol has the following adapter modules:

  * [methanol-gson][methanol_gson]: JSON conversion with Gson
  * [methanol-jackson][methanol_jackson]: JSON conversion with Jackson
  * [methanol-protobuf][methanol_protobuf]: Support for Protocol Buffers
  
Note that implementations are not service-provided by default. See each module's `README` for how
to install.

### `T` vs `Supplier<T>`

Most messaging libraries support either reading from a streaming source (e.g. `InputStream` or a
`Reader`), or from a memory buffer (e.g. `byte[]` or `String`). Streaming sources are more efficient
because they do not require having the whole thing in memory prior to processing.

#### The problem

Streaming sources are also blocking. They assume you can either read something if it's there or
keep blocking till it's available. This simply doesn't fit in the reactive world, which is
fundamentally non-blocking (you request a message and get notified when it arrives). You can try
to get around this by using `BodySubscribers.mapping(BodySubscribers.ofInputStream(), ...)` with a
`Function<InputStream, T>`. However, this exposes your code to multiple problems, including starving
the client out of threads and even lurking deadlocks due to a pre-JDK13
[bug][BodySubscribers_mapping_bug].

#### The solution

Following [Javadoc's][BodyHandlers_mapping_jdk13] advice, `MoreBodyHandlers` declares `T` and
`Supplier<T>` variants for dynamically handling a response. Use
[`MoreBodyHandlers::ofObject`][MoreBodyHandlers_ofObject] to get an `HttpResponse<T>`, which will 
typically buffer the body into memory then decode from there. This is fine for bodies with relatively
small sizes. Use [`MoreBodyHandlers::ofDeferredObject`][MoreBodyHandlers_ofDeferredObject] to get an
`HttpResponse<Supplier<T>>`, which will be completed immediately after headers are received,
*deferring* body processing till `Supplier::get` is called. This has better memory efficiency as it
reads from a streaming source, suiting cases where loading the whole body might cause problems. But
note that processing is done by the thread invoking the supplier.

[TypeRef]: https://mizosoft.github.io/methanol/1.x/doc/methanol/com/github/mizosoft/methanol/TypeRef.html
[BodyAdapter]: https://mizosoft.github.io/methanol/1.x/doc/methanol/com/github/mizosoft/methanol/BodyAdapter.html
[Encoder]: https://mizosoft.github.io/methanol/1.x/doc/methanol/com/github/mizosoft/methanol/Encoder.html
[Decoder]: https://mizosoft.github.io/methanol/1.x/doc/methanol/com/github/mizosoft/methanol/Decoder.html
[MoreBodyHandlers]: https://mizosoft.github.io/methanol/1.x/doc/methanol/com/github/mizosoft/methanol/MoreBodyHandlers.html
[BodyHandlers_mapping_jdk13]: <https://docs.oracle.com/en/java/javase/13/docs/api/java.net.http/java/net/http/HttpResponse.BodySubscribers.html#mapping(java.net.http.HttpResponse.BodySubscriber,java.util.function.Function)>
[BodySubscribers_mapping_bug]: <https://bugs.openjdk.java.net/browse/JDK-8219213>
[methanol_gson]: https://github.com/mizosoft/methanol/tree/master/methanol-gson
[methanol_jackson]: https://github.com/mizosoft/methanol/tree/master/methanol-jackson
[methanol_protobuf]: https://github.com/mizosoft/methanol/tree/master/methanol-protobuf
[MoreBodyHandlers_ofObject]: https://mizosoft.github.io/methanol/1.x/doc/methanol/com/github/mizosoft/methanol/MoreBodyHandlers.html#ofObject(com.github.mizosoft.methanol.TypeReference)
[MoreBodyHandlers_ofDeferredObject]: https://mizosoft.github.io/methanol/1.x/doc/methanol/com/github/mizosoft/methanol/MoreBodyHandlers.html#ofDeferredObject(com.github.mizosoft.methanol.TypeReference)
