# Changelog

## [2.0.0](https://github.com/udondan/hostlist_expression-ruby/compare/v1.0.4...v2.0.0) (2027-01-01)


### ⚠ BREAKING CHANGES

* Ruby 3.4 or newer is required.

### Features

* drop support for Ruby 3.3 ([#125](https://github.com/udondan/hostlist_expression-ruby/issues/125)) ([58f133a](https://github.com/udondan/hostlist_expression-ruby/commit/58f133a1e13247a1c45bb6d02e7c6c6963de56d5))

## [1.0.4](https://github.com/udondan/hostlist_expression-ruby/compare/v1.0.3...v1.0.4) (2026-11-09)


### Bug Fixes

* resolve code smell and support regexp special characters as range separator ([#46](https://github.com/udondan/hostlist_expression-ruby/issues/46)) ([068edd9](https://github.com/udondan/hostlist_expression-ruby/commit/068edd9c3cd32e9e6cde552d39e65dafb793c592))

## [1.0.3](https://github.com/udondan/hostlist_expression-ruby/compare/v1.0.2...v1.0.3) (2026-11-01)

Only development dependencies were updated. Nothing changed for users.

## [1.0.2](https://github.com/udondan/hostlist_expression-ruby/compare/v1.0.1...v1.0.2) (2026-10-26)

Only development dependencies were updated. Nothing changed for users.

## [1.0.1](https://github.com/udondan/hostlist_expression-ruby/compare/v1.0.0...v1.0.1) (2026-10-13)

Only development dependencies were updated. Nothing changed for users.

## [1.0.0](https://github.com/udondan/hostlist_expression-ruby/compare/v0.2.1...v1.0.0) (2026-09-15)


### ⚠ BREAKING CHANGES

* hostlist_expression("host.com") now returns ["host.com"] instead of "host.com".

### Bug Fixes

* always return an Array ([#12](https://github.com/udondan/hostlist_expression-ruby/issues/12)) ([48aff2f](https://github.com/udondan/hostlist_expression-ruby/commit/48aff2f3695433352aa63aabdb6a5b2d2ce52cd9))
* compare numeric range bounds numerically ([322c9fd](https://github.com/udondan/hostlist_expression-ruby/commit/322c9fdea3845ee4f4ad2cfec05db301e45437aa))
* derive zero padding from leading zeros, not the first bound ([9d4eee5](https://github.com/udondan/hostlist_expression-ruby/commit/9d4eee50c9717aa38d7a875d01daf8703aea91c2))
* derive zero padding from leading zeros, not the first bound ([86148f6](https://github.com/udondan/hostlist_expression-ruby/commit/86148f69ed31d83a99072ddcf0057b19747cb947))
