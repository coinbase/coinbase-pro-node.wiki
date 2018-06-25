# Initial Draft

**This was copied from [@rmm5t](http://github.com/rmm5t)'s list of suggestions [#148 (comment)](https://github.com/coinbase/gdax-node/issues/148#issuecomment-351431901):**

- [x]  Improve process for stable releases (including versioning, publishing, and documenting).
- [x]  Move towards a more stable v1.0 release (along with careful considerations of backwards-incompatible changes and interim releases leading up to a v1.0 release).
- [x]  Improve test coverage.
- [x]  Improve test suite build matrix for different dependency permutations (using circleci workflows or travisci matrices). (See #250)
- [ ]  Make the method signatures more consistent between one another.
- [ ] Most function arguments are optional or have defaults. Move toward a more consistent usage of _"keyword"_ using destructuring object parameters.
- [x]  Make the PublicClient and AuthenticatedClient more consistent between one another. Deprecate inconsistencies while providing a clean set of method signatures for moving forward. (See #178)
- [x] Make the `WebsocketClient` more resilient. Enable the `heartbeat` channel by default. (See #150)
- [ ] Make the `WebsocketClient` auto-reconnect if disconnected, etc.
- [x] Refactor auth object to `{ key, secret, passphrase }` (See #151)
- [x] Simplify `OrderbookSync` constructor signature (See #177)
- [x] Expose `AuthenticatedClient#placeOrder()` function (See #149)
- [ ] Respond to and/or clean out the open Issue and Pull-Request queue.
- [x] Fix error handling (See #210)

----

**This was copied from [@rmm5t](http://github.com/rmm5t)'s set of API refactor suggestions [#178 (comment)](https://github.com/coinbase/gdax-node/pull/178#issuecomment-354144035):**

> 1. Positional arguments for a library like this that wraps another REST API makes little sense. I think we should move this library towards keyword arguments as much as possible. 
>     1. Keyword arguments better document themselves. 
>     1. Keyword arguments allow for easier forwards compatibility changes. We can add features without affecting existing codebases.
> 1. The constructor for `PublicClient` and `AuthenticationClient` still don't match. This is a code-smell from an objected-oriented perspective. Both should use keyword arguments. This would allow you to instantiate either client interchangeably based on a variable pointing at the `class` as long as you expect to use the parent interface. e.g. This would further cleanup the `OrderbookSync` internal implementation.
> 
> Another concrete example:
> 
> ```js
> // Existing API signature (positional arguments make things unnecessarily messy)
> const ob = new OrderBookSync(['BTC-USD'],  'https://api.gdax.com', 'wss://ws-feed.gdax.com', { key, secret, passphrase })
> 
> //  Future potential API signature (far superior with keyword arguments)
> const productIDs = ['BTC-USD'];
> const auth = { key, secret, passphrase };
> const ob = new OrderBookSync({ productIDs, auth }); // order doesn't matter, no duplicate defaults
> ```
> 
> **Perhaps, keyword arguments need to wait until a v2.0 release**, _BUT_ these are the kinds of considerations that make more-frequent releases more important, because they allow the community to keep up with rapid development and change. Allow for change and prepare for change, but don't hold too tightly to backwards compatibility forever. 
> 
> Forwards compatibility is the more interesting and beneficial design paradigm.

----

**This was copied from [@fb55](http://github.com/fb55)'s [#56 (comment)](https://github.com/coinbase/gdax-node/issues/56#issuecomment-306560592):**

> I personally would like to get this library to a state where it can be used on gdax.com, which currently duplicates most of the logic (sadly not in a way that would be useful to open-source). To get there we should replace request with superagent, which would give us support for running inside of browsers and promises out of the box.

- [ ] Give us support for running inside of browsers and promises out of the box.

----

**This was copied from [@rmm5t](http://github.com/rmm5t)'s [#86 (comment)](https://github.com/coinbase/gdax-node/pull/86#issuecomment-355633592):**

I agree that this would make the callback interface more consistent with the promise interface , but the problem is that we have to consider backwards compatibility.

I'd be more in favor of changing the promise signature to resolve with a `response` object, but also injecting a `response.data` on that object (representing the parsed version of `response.body`). Nonetheless, this would also be a backwards incompatible change and would need to be reserved for a major version bump release. 

Pros/Cons: exposing the raw `response` object in the promise gives us better ability to monitor HTTP status codes, and HTTP headers (especially for pagination), but the problem is that it then binds us to our internal HTTP implementation. 

In truth, the best approach would be to return a reformatted, simpler `response` object that only looks like:

```js
{
  statusCode,
  statusMessage,
  headers,
  body,
  data,  // JSON parsed version of body
}
```

By keeping the `response` signature clean like this, we don't have to worry when/if we change the underlying HTTP library, and if we need to expose more information later, we can do so in a forwards-compatible way by just adding another normalized key to the simpler `response` object.


Steps I'd like to see:

- [ ] Change the returned `response` object to match the pattern described above
- [ ] Change the promise signature to return this `response` object instead of just the parsed `data`. This is backwards incompatible, and will require clients to reference `response.data` instead of just `data`.
- [ ] Drop the 3rd argument from the callback signature such that it matches the standard node callback pattern of `(err, value)` (this should also make it more compatible with node features such as [`util.promisify() in v8`](https://nodejs.org/api/util.html#util_util_promisify_original)).

----

**This was copied from [@nikulis](https://github.com/nikulis)'s [#56 (comment)](https://github.com/coinbase/gdax-node/issues/56#issuecomment-359216341):**

The discusson here (and on my (antiquidated) #86) moved into whether HTTP responses, or some representation of them, should be returned to users, which is also an interesting topic. I would be surprised if most users did want more network internals exposed - though if that were the case, I certainly wouldn't object to it being implemented that way.

From the perspective of a user of the library, I would like for pagination to be abstracted along with other http/network-layer internals like rate limiting - the thought being, if I cared about HTTP headers and such, I would just use a general http/request library directly and plug in the URLs myself. From gdax-node, I would rather get a promise with just the data (parsed response body). I do think it would be appropriate to include more response/network information on rejected Errors (i.e., If it works, I don't care about the network; if it doesn't work, I might want to know why.) @rmm5t suggests an implementation-agnostic response object format that I think could work nicely appended to an Error in that case.

Right now, the library already offers a bit of pagination-abstracting functionality in the PublicClient#getProductTradeStream() method. It accepts parameters tradesFrom and tradesTo, and is documented as "fetches all trades with IDs >= tradesFrom and <= tradesTo. Handles pagination and rate limits." tradesTo can also be a predicate function that accepts individual trade objects in order to decide where to stop, which I think is great. Maybe other paginated endpoints could work similarly, maybe with a version that returns a stream (or observable?) and another version that returns a promise that will just resolve with a single array when all are complete.