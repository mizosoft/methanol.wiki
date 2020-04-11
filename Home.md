# Introduction

*Note: This Wiki is under construction.*

***Methanol*** is a lightweight library that complements `java.net.http` for a more thorough HTTP
experience. It adds on to the module's API while fixing some of its limitations. Applications using
Java's non-blocking HTTP client shall find it more robust and easier to use with Methanol.

Goals:

* Provide lightweight extensions built on top of `java.net.http` to have a competent HTTP client
  that is suitable for most applications' needs.
* Enhance the client's API to make it more powerful and easier to use.
* Open the door for easier integration with other libraries commonly used in HTTP messaging.

Non-goals:

* Providing fancy low-level extensions like network interceptors or connection pooling control; we
  can only go as far as allowed by the client's API.

## Lightweight

Most features provided by Methanol are [reactive-streams](http://www.reactive-streams.org/) extensions.
It's a reactive HTTP client we're trying to extend after all. If you're wondering which of the wild
reactive-streams implementations Methanol is using, the answer is *none*. Methanol has its native
`Flow.*` implementations; the core module currently has zero runtime dependencies. This was resolved 
due to a couple of reasons:

* Most prominent reactive-streams implementations are non-trivial dependencies; Methanol is meant to
  be lightweight. Additionally, it doesn't *require* any fancy rx operators.
* Choosing an implementation over the other might not be suitable for some applications.
* Integration can be rather provided via separate modules.

Java's `SubmissionPublisher` could have worked in some cases, but it has awkward buffering policies
and requires asynchronous scheduling of subscriber signals, so it wasn't an option.

That being said, it's worth noting that Methanol's native `Flow.*` implementations are tested
thoroughly and validated against the [TCK][tck].
Additionally, they utilize a lot of optimizations common to the reactive-streams world, making them
fast and efficient.

## Modular

If you're comfortable with the Java module system, you'd feel right in home with Methanol. It's
composed of one core module, along with other optional modules that extend  core functionality 
and provide integration with other libraries (e.g `methanol.brotli` or `methanol.adapter.gson`).
Extensibility is achieved using Java's SPI mechanism implemented by the `ServiceLoader` class.

Note that, in order to have a logical package structure, some code that is not intended to be public
API is put in different packages that are un-exported by the containing module, but are visible from
the class-path's point of view. If you're not using the Java module system, you'll effectively
bypass any encapsulation it otherwise provides. In that case, consider any code under `internal`
packages as implementation details; it can be changed or removed without notice.

[tck]: https://github.com/reactive-streams/reactive-streams-jvm/tree/master/tck-flow
