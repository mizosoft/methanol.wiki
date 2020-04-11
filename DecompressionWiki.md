# HTTP compression

Compression makes data transmission in HTTP faster. Clients advertise their preferred compression
schemes when accessing a resource. Servers choose to send a compressed version of this resource
using one of those schemes, utilizing client's CPU capabilities to save both bandwidth and time.
It's almost always the case that you'd want your HTTP response compressed.

## Decompressing a response

One caveat concerning the HTTP client is that it has [no native decompression support][so_question].
A solution to this is to use a natively supported `InputStream` decompressor (e.g. `GZIPInputStream`) 
corresponding to the value of the `Content-Encoding` header. But this forces us to always use an
`InputStream` body, which effectively throws away most of the flexibility the client's API provides.
We're back at the blocking realm again! We can definitely do better that this.

With Methanol, all you need is to simply wrap your `BodyHandler` with
[`MoreBodyHandlers::decoding`][MoreBodyHandlers_decoding]:

```java
HttpResponse<String> response = client.send(request, MoreBodyHandlers.decoding(BodyHandlers.ofString()));
```

And that's it! The new `BodyHandler` will intercept the response, checking if a `Content-Encoding`
header is present. If so, the body is decompressed accordingly. Otherwise, it acts as a no-op and
delegates to your handler directly.

Note that it doesn't matter which `BodyHandler` you are using; you can have whatever response body
type you want! 

Note also that, if the response is compressed, your handler won't see any `Content-Encoding` or
`Content-Length` headers. This is simply because they'll be outdated in that case.

## BodyDecoder

What makes this possible is the [`BodyDecoder`][BodyDecoder] interface. A `BodyDecoder` is a normal
`BodySubscriber` but with the added semantics of a `Flow.Processor`. It intercepts the flow of bytes
from the HTTP client and decodes each `List<ByteBuffer>` individually. It then forwards the decoded
bytes into a downstream `BodySubscriber`, which itself converts those into the desired response
body. A `BodyDecoder.Factory` for a certain encoding is registered as a service-provider. What the
handler returned by `MoreBodyHandlers::decoding` does is that it looks up a registered
`BodyDecoder.Factory` matching the inferred response encoding. It then returns a `BodyDecoder` 
instance created by that factory with the given handler's result as it's downstream.

### Scheduling signals

A `BodyDecoder` has two modes for scheduling downstream signals:

* **Synchronous**: The decoder processes and submits downstream items in the same thread supplying
  the compressed bytes. This is normally a thread in the HTTP client's `Executor`.
* **Asynchronous**: The decoder dispatches downstream signals to a custom `Executor`. This can lead
  to overlapped processing between the two subscribers (both can work asynchronously at different
  rates). Note, however, that the overhead of managing the executor itself might overwhelm any
  improvement gained from the decoder and the downstream running asynchronously, possibly decreasing
  performance. It's generally a good idea to use the synchronous mode and only switch if measurement 
  detects any improvement gained from the asynchronous mode.

## Adding your decoders

Adding support for a certain encoding is a matter of providng a `BodyDecoder.Factory`
implementation. However, implementing the `Flow.Publisher` semantics of `BodyDecoder` can be a
challenge if you're not using a reactive-streams library. [`AsyncBodyDecoder`][AsyncBodyDecoder] is
provided for that purpose. This class, along with its sibling interface
[`AsyncDecoder`][AsyncDecoder], allows you to only focus on your decompression logic. For the sake
of an example, let's add support for the `identity` encoding (note that this is not really needed as
 `identity` is not a valid value for `Content-Encoding`).

Decoding is simply done as zero or more `decode(source, sink)` rounds finalized by one final round,
each with the currently available input. After the final round, `AsyncDecoder` must've completely
exhausted the source.

```java
public class IdentityBodyDecoderFactory implements BodyDecoder.Factory {
  private static final String IDENTITY = "identity";
  
  public IdentityBodyDecoderFactory() {}

  @Override
  public String encoding() {
    return IDENTITY;
  }

  @Override
  public <T> BodyDecoder<T> create(BodySubscriber<T> downstream) {
    return new AsyncBodyDecoder<>(new IdentityDecoder(), downstream);
  }

  @Override
  public <T> BodyDecoder<T> create(BodySubscriber<T> downstream, Executor executor) {
    return new AsyncBodyDecoder<>(new IdentityDecoder(), downstream, executor);
  }
  
  private static final class IdentityDecoder implements AsyncDecoder {
    private IdentityDecoder() {}

    @Override
    public String encoding() {
      return IDENTITY;
    }

    @Override
    public void decode(ByteSource source, ByteSink sink) {
      while (source.hasRemaining()) {
        sink.pushBytes(source.currentSource());
      }
    }

    @Override
    public void close() {}
  }
}
```

Then declare your provider to be discoverable by Methanol. For example if you're using the module
path, your `module-info.java` should have a `provides...with` clause like this:

```java
module my.module {
  ...
  provides BodyDecoder.Factory with IdentityBodyDecoderFactory;
}
```

The core module has default support for deflate and gzip. There is also a module providing
support for brotli.

[so_question]: https://stackoverflow.com/questions/53502626/does-java-http-client-handle-compression
[MoreBodyHandlers_decoding]: <https://mizosoft.github.io/methanol/1.x/doc/methanol/com/github/mizosoft/methanol/MoreBodyHandlers.html#decoding(java.net.http.HttpResponse.BodyHandler>
[BodyDecoder]: https://mizosoft.github.io/methanol/1.x/doc/methanol/com/github/mizosoft/methanol/BodyDecoder.html
[AsyncBodyDecoder]: https://mizosoft.github.io/methanol/1.x/doc/methanol/com/github/mizosoft/methanol/dec/AsyncBodyDecoder.html
[AsyncDecoder]: https://mizosoft.github.io/methanol/1.x/doc/methanol/com/github/mizosoft/methanol/dec/AsyncDecoder.html
