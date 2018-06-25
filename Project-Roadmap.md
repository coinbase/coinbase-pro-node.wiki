# Initial Draft

This was copied from @rmm5t's list of suggestions (https://github.com/coinbase/gdax-node/issues/148#issuecomment-351431901).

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