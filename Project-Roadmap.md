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

**This was copied from @fb55's [#56 (comment)](https://github.com/coinbase/gdax-node/issues/56#issuecomment-306560592):

> I personally would like to get this library to a state where it can be used on gdax.com, which currently duplicates most of the logic (sadly not in a way that would be useful to open-source). To get there we should replace request with superagent, which would give us support for running inside of browsers and promises out of the box.

- [ ] Give us support for running inside of browsers and promises out of the box.

----