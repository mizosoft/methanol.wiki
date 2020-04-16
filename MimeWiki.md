# Media types

Media types (or more formally, [MIME types][mime_types]) are the web's notion of file extensions.
They play a very important role in identifying how a response body should be approached. Java
doesn't have a standard way of representing or manipulating media types. For that purpose, Methanol
provides a non-trivial [`MediaType`][MediaType] class.

## Creating a `MediaType`

You can obtain a `MediaType` instance from its individual components:

```java
MediaType appJsonUtf8 = MediaType.of("application", "json", Map.of("charset", "utf-8"));
```

Or parse it from its string representation:

```java
MediaType appJsonUtf8 = MediaType.parse("application/json; charset=utf-8");
```

You can then query each of its components like the type or charset. This may come in handy, for
example, in identifying the charset of a response:

```java
HttpResponse<CharBuffer> response = client.send(request, info -> {
  Charset charset = info.headers()
      .firstValue("Content-Type")
      .map(type -> MediaType.parse(type).charsetOrDefault(StandardCharsets.UTF_8))
      .orElse(StandardCharsets.UTF_8);
  return BodySubscribers.mapping(BodySubscribers.ofByteArray(), b -> charset.decode(ByteBuffer.wrap(b)));
});
```

### Media ranges

A `MediaType` also defines a range to which a set of media types belong, including itself. These are
called [media ranges][media_ranges] and are often used in places like the `Accept` header.

You can create a media range like any other media type:

```java
MediaType anyText = MediaType.parse("text/*");
assertTrue(anyText.hasWildcard());
```

Then check for inclusion of other types (or ranges) with `MediaType::includes`:

```java
MediaType textHtml = MediaType.parse("text/html");
assertTrue(anyText.includes(textHtml));

MediaType appJson = MediaType.parse("application/json");
assertFalse(anyText.includes(appJson));
```

There is also `MediaType::isCompatibleWith` which similarly checks for inclusion but is commutative.

```java
MediaType textPlain = MediaType.parse("text/plain; charset=utf-8");
assertTrue(anyText.isCompatibleWith(textPlain));
assertTrue(textPlain.isCompatibleWith(anyText));
```

This is particularly useful when it comes to implementing generic [`BodyAdapters`](ConversionWiki.md).

## `MimeBodyPublisher`

`MimeBodyPublisher` is a mixin-style interface for body publishers that know their body's media
type. The interface is recognized by [multipart bodies][multipart_bodies] and the
[extended `HttpClient`](MethanolClientWiki.md) in that any `MimeBodyPublisher` will have it's
`Content-Type` header implicitly added.

You can adapt an existing `BodyPublisher` into a `MimeBodyPublisher` using
[`MoreBodyPublishers::ofMediaType`][MoreBodyPublishers_ofMediaType]:

```java
static MimeBodyPublisher ofMimeBody(String body, MediaType mediaType) {
  Charset charset = mediaType.charsetOrDefault(StandardCharsets.UTF_8);
  BodyPublisher bodyPublisher = BodyPublishers.ofString(body, charset);
  return MoreBodyPublishers.ofMediaType(bodyPublisher, mediaType);
}
```

Methanol's `BodyPublisher` implementations that know a concrete media type for their bodies
(e.g. `MultipartBodyPublisher`) are already `MimeBodyPublishers`, so you don't have to convert them.

[mime_types]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types
[MediaType]: https://mizosoft.github.io/methanol/1.x/doc/methanol/com/github/mizosoft/methanol/MediaType.html
[media_ranges]: https://tools.ietf.org/html/rfc7231#section-5.3.2
[multipart_bodies]: ./FormSubmissionWiki.md#multipart
[MoreBodyPublishers_ofMediaType]: <https://mizosoft.github.io/methanol/1.x/doc/methanol/com/github/mizosoft/methanol/MoreBodyPublishers.html#ofMediaType(java.net.http.HttpRequest.BodyPublisher,com.github.mizosoft.methanol.MediaType)>
