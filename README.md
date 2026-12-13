# Transloadit Ruby SDK and Minitest hash expectations

This focused replay exercises the 13 expectations from [Transloadit issue 95](https://github.com/transloadit/ruby-sdk/issues/95), reported November 11, 2026. It makes no live requests. It runs existing offline examples in the SDK, including WebMock transport tests.

## Inputs

- The SDK's `lib/`, license, test helper and six affected test files are unchanged from [e56eba2](https://github.com/transloadit/ruby-sdk/tree/e56eba2a0ee76398835a8b673856ebe112324b4e), version 4.1.0. Our Rake task selects the affected examples by name with seed 95, disables coverage and Node parity, and prints the loaded Minitest file and lockfile hashes. The upstream checkout had no committed bundle lock. This focused bundle uses Ruby 3.4.8 and Bundler 2.6.9 on x86-64 Linux with a new checksummed lock and Prism 1.x for both snapshots.
- [Minitest 3e0bcb0](https://github.com/minitest/minitest/commit/3e0bcb0ce70e60fbb801dcf9f310e4da162d3b9d) changed expectation delegation on May 26, 2026. Its parent is `83d937146c863abd0414e983415c77f228b3a8d0`. Both snapshots report 6.0.6. The [producer demo](https://github.com/commitkin/demo-minitest) packages their original library trees and README with the same minimal gemspec derived from the upstream Hoe Rakefile. Minitest released the change in 6.1.0 on November 6.
- [The November 12 fix](https://github.com/transloadit/ruby-sdk/pull/96) wraps each expected hash in braces so it stays positional. `demo/braces.patch` is exactly the first commit, `5f6ac943d18ad96732854053f071babbcd884a13`. The later CI and warning edits are excluded.

## Try the release

In a clean checkout run `bundle install`, then `bundle exec rake test` with the locked Minitest 6.1.0. Apply `git apply demo/braces.patch` and rerun the same command. The test runner requires no credentials. Commitkin uses the same command with each packaged source snapshot substituted for the locked release and network access disabled.
