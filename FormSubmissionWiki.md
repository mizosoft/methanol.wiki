# Sending form bodies

Methanol makes it easy to submit form bodies in multiple formats.

## URL-encoded

[`FormBodyPubliher`][FormBodyPublisher] implements the `application/x-www-form-urlencoded` format
often used with `<form>` HTML tags. Data in this body is added as a sequence of basic `String`
key-value pairs and serialized into a URL-encoded string.

### `FormBodyPublisher` example

In this example, a Wikipedia article is downloaded to the filesystem using a search query:

```java
Methanol client = Methanol.newBuilder()
    .baseUri("https://en.wikipedia.org")
    .redirect(HttpClient.Redirect.NORMAL)
    .build();
FormBodyPublisher body = FormBodyPublisher.newBuilder()
    .query("search", "Bohemian Rhapsody")
    .build();
MutableRequest request = MutableRequest.POST("/wiki/Main_Page", body);

System.out.println("Sending form body: " + body.encodedString());
HttpResponse<Path> response =
    client.send(request, BodyHandlers.ofFile(Path.of("bohemian_rhapsody.html")));
if (response.statusCode() != 200) {
  throw new IOException("unexpected response code: " + response.statusCode());
}
System.out.println("Saved to: " + response.body());
```

Note that `FormBodyPublisher` implements [`MimeBodyPublisher`](MimeWiki.md#mimebodypublisher) so it
knows it's request's `Content-Type`, which will be transparently added by the
[`Methanol`](MethanolClientWiki.md) client.

## Multipart

[`MultipartBodyPublisher`][MultipartBodyPublisher] implements the more flexible `multipart` format.
This format is often used with file uploads and sending composite bodies with mixed schemes. A
multipart body has one or more parts separated by a boundary, where each part is itself another
`BodyPublisher` with `HttpHeaders` that describe it. The default multipart subtype is `form-data`,
but you can use any other subtype as well. `MultipartBodyPublisher.Builder`'s API is flexible enough
for adding any combination of body parts you want. The builder also has convenient methods for
directly adding form parts (those with a `Content-Disposition: form-data` header).

### `MultipartBodyPublisher` example

This example uploads an image to the [imgur][imgur] image sharing service using a multipart body:

```java
Methanol client = Methanol.newBuilder()
    .baseUri("https://api.imgur.com/3/")
    .build();
MultipartBodyPublisher imageUpload = MultipartBodyPublisher.newBuilder()
    .textPart("title", "Meme of the day")
    .filePart("image", Path.of("memes/my_ultra_fresh_meme.png"))
    .build();
MutableRequest request = MutableRequest.POST("upload", imageUpload)
    .header("Authorization", "Client-ID " + System.getenv("IMGUR_CLIENT_ID"));

HttpResponse<Reader> response = client.send(request, MoreBodyHandlers.ofReader());
if (response.statusCode() != 200) {
  throw new IOException("unexpected response code: " + response.statusCode());
}
try (Reader reader = response.body()) {
  String link = com.google.gson.JsonParser.parseReader(reader)
      .getAsJsonObject()
      .getAsJsonObject("data")
      .get("link")
      .getAsString();
  System.out.println("Link: " + link);
}
```

Note that if a file part is added without specifying a `MediaType`, the builder will ask the system
for one using the provided `Path`. If it fails to do so, `application/octet-stream` will be used.
Since the `png` format is recognized by most systems, the image part added in the previous example
will normally have a `Content-Type: image/png` header appended. Text parts will have a `text/plain`
media type (with a `charset` of `utf-8` if not explicitly stated).

You can explicitly specify a form-part's media type by adding it as a `MimeBodyPublisher`:

```java
String xmlDoc = ...
MediaType appXml = MediaType.of("application", "xml");
MultipartBodyPublisher form = MultipartBodyPublisher.newBuilder()
    .formPart("document", MoreBodyPublishers.ofMediaType(BodyPublishers.ofString(xmlDoc), appXml))
     ...
    .build();
```

### Custom subtypes

`MultipartBodyPublisher.Builder` also allows setting a custom `MediaType` for the multipart body
itself (it must have a `multipart` top-level type of course):

```java
HttpHeaders partHeaders = ...
BodyPublisher partBody = ...
MultipartBodyPublisher mixedBody = MultipartBodyPublisher.newBuilder()
    .mediaType(MediaType.of("multipart", "mixed"))
    .part(MultipartBodyPublisher.Part.create(partHeaders, partBody))
     ...
    .build();
```

[FormBodyPublisher]: https://mizosoft.github.io/methanol/1.x/doc/methanol/com/github/mizosoft/methanol/FormBodyPublisher.html
[MultipartBodyPublisher]: https://mizosoft.github.io/methanol/1.x/doc/methanol/com/github/mizosoft/methanol/MultipartBodyPublisher.html
[imgur]: https://imgur.com
