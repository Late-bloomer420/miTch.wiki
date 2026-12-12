Welcome to the miTch wiki!

## Cloudflare Worker

To build the demo Worker and run its local smoke tests, follow the
[Worker guide on the default branch](https://github.com/Late-bloomer420/miTch/blob/master/deploy/cloudflare-worker/README.md).
The [Cloudflare Worker Check](https://github.com/Late-bloomer420/miTch/blob/master/.github/workflows/ci.yml)
runs the build and smoke suite in CI. Both use Node and in-memory KV for the tests.
