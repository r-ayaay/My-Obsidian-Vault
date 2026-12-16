---

---
**Tags:** #development #software-design
**Date:** 12-11-2026

## What a Contract Is
**Contract** = the externally observable promise of a function — what it takes, what it gives back, and what it guarantees — independent of how it's computed.
**Implementation** = the actual code that fulfills that promise internally.

The contract is usually made of these pieces:

1. **Signature** — name, parameter names/types, return type.
2. **Preconditions** — what must be true of the inputs for the function to behave as promised (e.g. "percent must be between 0 and 100").
3. **Postconditions** — what must be true of the output given valid inputs (e.g. "returns a number ≤ the input price").
4. **Error behavior** — what happens when preconditions are violated (throws? returns null? returns a Result type?).
5. **Side effects** — does it mutate anything, hit a DB, call an API? (or is it pure?)

None of that requires implementation detail. "How" — loops vs. recursion, which library, caching strategy — is implementation, and it's free to change later as long as the contract still holds.

## Example: An API Contract
So for `GET /category` in a project, the contract is:

- _Input:_ send a GET request to this URL, with a valid JWT in the auth header.
- _Output:_ you'll get back a `MyCategoriesResponse` JSON object with these specific fields.

That's the whole deal. The frontend agrees to send requests exactly that way, and the backend agrees to respond exactly that way. As long as both sides honor that agreement, each side is free to change its own internals without telling the other.

## Explaining a Contract (Interview Script)
A layered answer for walking someone through the idea out loud — analogy first, then a technical restatement, then your own code as proof you've actually built one.

**1. The analogy:**
"A contract is like a restaurant menu. The menu tells you exactly what you can order, what format to order it in, and what you'll get back. You don't need to know how the kitchen cooks it — you just need to know: if I ask for 'item #4', I get back a specific dish. The kitchen can change recipes, chefs, even swap suppliers, and as long as 'item #4' still arrives looking and tasting the same, you never notice."

**2. Tie it to the API:**
"An API contract is the same idea, formalized: it's an agreement that says _if you send a request shaped exactly this way, you will get a response shaped exactly this way_ — regardless of what happens internally to produce it."

**3. Ground it in a real example** (see [Example: An API Contract](#example-an-api-contract) above).

**4. One-sentence version, if they want it even shorter:**
"A contract is the fixed, agreed-upon shape of a request and its response — it's the promise both sides rely on so they can change independently without breaking each other."

## Related
[[(API) Application Programming Interface]]
[[(TDD) Test Driven Development]]
