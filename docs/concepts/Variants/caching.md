---
sidebar_position: 2
id: concepts-variant-caching
title: Variant Caching
sidebar_label: "Caching"
---

When variants are generated eagerly or on-demand, they are cached in your configured object store. If a matching
cached variant already exists, Konifer returns it. Otherwise, Konifer generates the variant and persists it for future
requests.

Caching works the same way for eager and on-demand variants; only the time of initial generation differs.

## Normalized Variant Requests

Konifer normalizes variant requests when possible so that equivalent transformations resolve to the same cached
variant. This prevents duplicate variants from being generated and stored when different requests produce the same
result.

For example, these two requests generate the same variant:

```http
GET /assets/users/123/profile-picture?flip=h&rotate=180
```

```http
GET /assets/users/123/profile-picture?flip=v
```

The first requests a variant that is horizontally flipped and rotated 180 degrees. The second requests a vertically
flipped variant. Although the requests are different, the resulting image is the same, so Konifer can reuse the same
cached variant.

Konifer also checks each [padding minimum](../../reference/image-transformation-reference.md#minimum-canvas-size)
after resizing and fixed padding. If the original is at least 200 pixels tall, a request with only
`pad-to-height=200` returns the original and uses no cache slot. For a 320×240 original, `pad-to-height=320`
and `pad-to-width=320&pad-to-height=320` share one variant because only the height needs padding.

For [pixel variants](../pixels.md), channel order and layout form part of the normalized request. RGB and BGR output
use separate cached variants, as do interleaved and planar color buffers. Grayscale output normalizes to interleaved
layout, so requesting `gray` with either layout reuses the same variant when the other transformations match.

## Cache Misses

If no cached variant matches the normalized request, Konifer generates the variant from the original variant and stores
it in the object store.

## Cache Size Limit

By default, Konifer caches up to 16 generated variants per asset. The original variant does not count toward this
limit.

Set `transform.retention.cache.max-variants` in Path Configuration to change the limit:

```hocon
paths {
  "/**" {
    transform {
      retention {
        cache {
          max-variants = 16
          access-score-half-life = 1h
        }
      }
    }
  }
}
```

`max-variants` must be a positive integer and must exceed the number of eager variants configured for the path.

### Eviction Policy

Konifer checks the limit after it finishes generating and uploading a variant. If the new variant would exceed the
limit, Konifer keeps it and evicts existing generated variants until the cache returns to the configured size. Konifer
does not count the original variant or variants whose uploads remain pending.

With PostgreSQL, Konifer evicts the variant with the lowest access score first. Each access increases a variant's score,
and the score decays over time. The `access-score-half-life` property controls the decay rate: a variant's score falls
by half after one half-life without another access. The default half-life is 1 hour.

If you request an evicted variant, Konifer registers a cache miss, regenerates the variant, and may evict another cached
variant to stay within the limit.

## Expiration

Cached variants can also expire depending on your Path Configuration. See [Variant Expiration](expiration.md).
