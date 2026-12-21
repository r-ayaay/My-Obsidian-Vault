---

---
**Tags:** #development #API
**Date:** 12-15-2026

## What is an API
Application Programming Interface — a term that sounds complex to people who aren't familiar with tech, and way too long for what it actually does, which is just connecting apps together.

There are two primary ways of computers can receive and transmit data.
1. Human Interface Devices - Mouse, Keyboard, Etc
2. APIs (Application Programming Interface) - Application to Application

The keyword here is the `INTERFACE` part of API: it's a way one thing interacts with another. Take "UI" (User Interface) — it lets us interact with an application through what's displayed on the screen, like buttons and text fields. An API is the same idea, except the interaction happens through a program/code instead of buttons.

An API is a **[[Contract]]** that lets two systems, usually the application and a remote server, communicate without needing to know each other's internal implementation. When you use an API you're making a request to a server, asking it to do something or give back some data. but that request has to go somewhere specific, it needs an address, and that address is called an **[[Endpoint]]**.

The key idea is separation of concerns — the frontend doesn't need to know how the backend processes a request internally, like which service or database call it makes. It only needs to know the contract: the URL, the HTTP method, the request format, and the response format.

They're vital because they let different software systems talk to each other.

> For example, in a Spring Boot backend I worked on, we had a `CategoryController` exposing an endpoint like `GET /category`. The contract is: call this URL with a GET request and a valid auth token, and you'll get back a `MyCategoriesResponse` JSON object. The mobile app calling it doesn't know or care that internally this hits a `CategoryService` which queries a database — it just knows "if I hit this endpoint this way, I get this shape of data back." That's the API. The controller is just my implementation of that contract on the backend side.

## Versioning

For example, in a CategoryController, `categoryService.getCategories(...)` currently queries Postgres directly. Later you add a Redis cache in front of it, or you switch the underlying query from a JOIN to two separate queries for performance. The endpoint is still `GET /category`, it still takes a JWT, it still returns a `MyCategoriesResponse` with the same fields. The frontend notices _nothing changed_ — faster maybe, but same contract. **No version bump needed.**

Now say you decide `MyCategoriesResponse` needs to return paginated results instead of a flat array, or you rename a field, or remove one the frontend depends on. That's a **breaking change to the contract**, not just internals. Old app versions in the field (people haven't updated their app yet) would break if you just changed `/category` in place. So you either:

- version it (`/v2/category`, or a header-based version), so old clients keep hitting the old contract while new clients opt into the new one, or
- make it _additive only_ (add a new optional field, don't remove/rename existing ones) so old clients don't break — this avoids needing a version at all.

So to directly answer your question: **contract versioning is specifically about protecting against contract-breaking changes.** Most internal changes (refactors, performance improvements, swapping a database, adding caching) don't touch the contract, so they need zero versioning. You only reach for versioning when the request/response shape itself has to change incompatibly, which is exactly the case you described ("change the endpoint if the response shape changes").

Put another way: _all contract changes may need versioning, but not all internal changes are contract changes._

## Contract
See also: [[Contract]]

"I understand what a contract is but I can't explain it."

Here's a simple way to say it that doesn't require any jargon: