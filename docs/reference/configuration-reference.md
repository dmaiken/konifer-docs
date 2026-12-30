---
sidebar_position: 5
id: configuration-reference
title: Configuration Reference
sidebar_label: "Configuration Properties"
---

Snippets show default values where a property has one.

## Environment Variables

Properties that have an environment variable specified will override the respective property in `konifer.conf`.

The order of configuration precedence is:

1. Environment variable (for available properties)
2. Property in `konifer.conf`
3. Default value (if specified)

For OpenAI Decisions, supply `OPENAI_API_KEY` through the [container environment](../operate/deployment.md#rule-providers).

## Datastore

Properties for configuring the datastore.

```hocon
data-store {
  provider = postgresql
  postgresql {
    database = konifer
    host = localhost
    port = 5432
    user = postgres
    password = ""
  }
}
```

| Property                         | Description                           | Allowed Input             | Default      | Environment variable |
|:---------------------------------|:--------------------------------------|:--------------------------|:-------------|:---------------------|
| `data-store.provider`            | The implementation of your data store | `in-memory`, `postgresql` | `postgresql` | IN_MEMORY*           |
| `data-store.postgresql.database` | Database to use within the RDBMS      | String                    | `konifer`    |                      |
| `data-store.postgresql.host`     | Postgresql host                       | String                    | `localhost`  |                      |
| `data-store.postgresql.port`     | Postgresql port                       | Integer                   | 5432         |                      |
| `data-store.postgresql.user`     | Postgresql user                       | String                    | `postgres`   | PG_USER              |
| `data-store.postgresql.password` | Postgresql password                   | String                    | `""`         | PG_PASSWORD          |
| `data-store.postgresql.ssl-mode` | Postgresql SSL Mode                   | String                    | `prefer`     |                      |

If `IN_MEMORY=true` is set as an environment variable, both the data store and object store providers will be set to
`in-memory`.

### Timestamp storage and upgrades

Konifer stores application timestamps in PostgreSQL `TIMESTAMPTZ` columns and applies schema migrations at startup.
The timestamp migration interprets existing timezone-less values as UTC, preserving the convention used by earlier
Konifer versions. Audit stored timestamps before upgrading if an earlier deployment used non-UTC database sessions
or external writers.

Back up an existing database and stop older Konifer instances before starting the upgraded version. Keep old writers
stopped during migration and deploy the matching client version for the new UTC timestamp response format.

## HTTP

```hocon
http {
  # Optional
  public-url = "https://images.example.com"
}
```

| Property          | Description                                                                                       | Allowed Input                              | Default |
|:------------------|:--------------------------------------------------------------------------------------------------|:-------------------------------------------|:--------|
| `http.public-url` | Base URL for service delivery URLs and absolute asset `Location` headers. See the behavior below. | Any URL beginning with http:// or https:// | None    |

When `http.public-url` is omitted, Konifer uses the scheme, host, and port of the incoming request. This keeps local
setup working without additional configuration. Set it when Konifer must generate URLs for a different public origin,
such as when TLS terminates at a reverse proxy. Konifer does not interpret forwarded headers to determine this value.

## API

Properties for enabling optional API endpoints.

```hocon
api {
  rule-evaluation {
    enabled = false
    providers = [local]
  }
}
```

| Property                        | Description                                                                   | Allowed Input                   | Default   |
|:--------------------------------|:------------------------------------------------------------------------------|:--------------------------------|:----------|
| `api.rule-evaluation.enabled`   | Enables `POST /rule-evaluations` for testing rule definitions against images. | Boolean                         | `false`   |
| `api.rule-evaluation.providers` | Providers clients may use when the API is enabled.                            | List of `local` and/or `openai` | `[local]` |

When disabled, the endpoint returns `404 Not Found`. To enable it, set `enabled = true` and choose the providers.

| `providers` | Required for the API |
| --- | --- |
| `[local]` | SigLIP2 model pack |
| `[openai]` | `OPENAI_API_KEY` |
| `[local, openai]` | Both the model pack and the key |

If the list is empty or a required key or model pack is missing, the enabled API prevents Konifer from starting.
Each requested definition defaults to `local`, so clients of an
OpenAI-only API must specify `openai`. The list applies only to client requests. You can use OpenAI for
[upload rules](../concepts/upload-rules.md#openai-decisions) while keeping the API local.

Allowing `openai` lets callers make paid requests with your server's key. See
[Deployment](../operate/deployment.md#rule-providers) for access controls and provider setup.

Konifer also registers Swagger UI at `/api/docs` and its generated JSON specification at `/api/docs/openapi.json`
without an enablement flag. See [OpenAPI](api/openapi.md).

## Object Store

Properties for configuring the datastore.

```hocon
object-store {
  provider = filesystem
  s3 { # No defaults - overrides Default Provider Chain if supplied
    access-key = "[no default]"
    endpoint-url = "[no default]"
    region = "[no default]"
    secret-key = "[no default]"
  }
  filesystem {
    mount-path = "[no default]"
  }
}
```

| Property                             | Description                                                       | Allowed Input                       | Default      | Environment variable |
|:-------------------------------------|:------------------------------------------------------------------|:------------------------------------|:-------------|:---------------------|
| `object-store.provider`              | The implementation of your object store                           | `in-memory`, `s3`, `filesystem`     | `filesystem` | IN_MEMORY*           |
| `object-store.s3.access-key`         | The access key of your S3 (or S3-compatible) object store         | String                              | None         |                      |
| `object-store.s3.endpoint-url`       | The endpoint URL of your S3 (or S3-compatible) object store       | String                              | None         |                      |
| `object-store.s3.region`             | The region of your object store                                   | String                              | None         |                      |
| `object-store.s3.secret-key`         | The secret key of your object store                               | String                              | None         | S3_SECRET_KEY        |
| `object-store.s3.force-path-style`   | Communicate with S3 API using path-style or virtual-host style    | Boolean                             | `false`      |                      |
| `object-store.filesystem.mount-path` | The path that your filesystem is mounted to within your container | Valid Linux path (ex: `/mnt/store`) | None         |                      |

If `IN_MEMORY=true` is set as an environment variable, both the data store and object store providers will be set to
`in-memory`.

## Source

```hocon
source {
  url {
    allowed-domains = []
    max-bytes = 20MB
  }
  multipart {
    max-bytes = 20MB
  }
}
```

| Property                     | Description                                                                         | Allowed Input                  | Default |
|:-----------------------------|:------------------------------------------------------------------------------------|:-------------------------------|:--------|
| `source.url.allowed-domains` | Domains Konifer may access for asset storage and rule evaluation from a URL source. | Any valid domain               | `[]`    |
| `source.url.max-bytes`       | Maximum asset or rule evaluation image size downloaded from a URL .                 | Positive byte size (see below) | `20MB`  |
| `source.multipart.max-bytes` | Maximum asset or rule evaluation image size supplied as multipart content.          | Positive byte size (see below) | `20MB`  |

Byte sizes can be exact byte counts, such as `20000000`, or strings with a case-insensitive unit. Decimal units are
`B`, `KB`, `MB`, and `GB`; binary units are `KiB`, `MiB`, and `GiB`. The numeric part must be a positive integer. For
example, `20MB` is 20,000,000 bytes, while `20MiB` is 20,971,520 bytes.

## Variant Profiles

```hocon
variant-profiles {
  # Empty by default
  "profile-name" {
  }
}
```

| Property           | Description                                                                                                            | Allowed Input          | Default |
|:-------------------|:-----------------------------------------------------------------------------------------------------------------------|:-----------------------|:--------|
| `variant-profiles` | Map of defined variant profiles that can be used for eager variants and on-demand variants. Keyed by the profile name. | Variant profile object | `{}`    |

All [image transformation parameters](image-transformation-reference.md#parameter-reference) can be used within a variant
profile object.

For example, define a raw pixel profile for a 224×224 BGR input with one plane per channel:

```hocon
variant-profiles {
  vision-input {
    format = pixels
    width = 224
    height = 224
    fit = fill
    color-space = srgb
    pixel-channels = BGR
    pixel-layout = planar
  }
}
```

Request it with `?profile=vision-input`, or reference it in `transform.eager-variants`. The same `format`,
`pixel-channels`, and `pixel-layout` properties work in `transform.preprocessing` when `enabled = true`. The defaults
are `RGB` and `interleaved`; `gray` uses one channel and normalizes to `interleaved`. See
[Raw Pixels](../concepts/pixels.md) for preprocessing behavior and color-space constraints.

## Rule Definitions

Rule definitions are global image classification rules that can be referenced by path-level upload rulesets.
They are empty by default.

```hocon
rule-definitions {
  "rule-name" {
    prompts = [
      "a visual description of the content to detect"
    ]
    threshold = 0.70
  }
}
```

| Property                            | Description                                               | Allowed Input                                         | Default                                    |
|:------------------------------------|:----------------------------------------------------------|:------------------------------------------------------|:-------------------------------------------|
| `rule-definitions`                  | Named rules for path-level upload rulesets.               | Rule definition object                                | `{}`                                       |
| `rule-definitions.<name>.provider`  | Where Konifer evaluates this rule.                        | `local` or `openai`                                   | `local`                                    |
| `rule-definitions.<name>.model`     | Model identifier. Required for OpenAI.                    | Local model or a Decisions model such as `gpt-6-luna` | `siglip2-base-patch16-224` for local rules |
| `rule-definitions.<name>.prompts`   | Descriptions for SigLIP2 or a yes/no question for OpenAI. | 1–100 distinct local prompts or one OpenAI question   | None                                       |
| `rule-definitions.<name>.threshold` | Minimum score for a match, inclusive.                     | `0.0` through `1.0`                                   | None                                       |

Names must be unique ignoring case, non-blank, and at most 32 characters long. Konifer trims each prompt and
requires 1–256 characters. It lowercases local prompts and preserves the capitalization of OpenAI questions.

Konifer checks the prerequisites for every configured definition at startup, even if the Rule Evaluation API
is disabled. See [Rule providers](../operate/deployment.md#rule-providers).

## Variant Generation

```hocon
variant-generation {
  queue-size = 1000
  synchronous-priority = 80
  workers = [number of available CPU cores]
}
```

| Property                                  | Description                                                                                                                    | Allowed Input    | Default                  |
|:------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------|:-----------------|:-------------------------|
| `variant-generation.queue-size`           | Amount of variant generation requests that can be queued up awaiting processing. Requests over this limit suspend the request. | Positive integer | 1000                     |
| `variant-generation.synchronous-priority` | Percentage priority to give to synchronous variant generation tasks. The remaining priority is reversed for async tasks.       | 1-99             | 80                       |
| `variant-generation.workers`              | Amount of concurrent image processor workers                                                                                   | Positive integer | # of available CPU cores |

## URL Signing

```hocon
url-signing {
  enabled = false
  algorithm = hmac_sha256
  secret-key = "[no default]"
}
```

| Property                 | Description                                    | Allowed Input                               | Default       | Environment variable   |
|:-------------------------|:-----------------------------------------------|:--------------------------------------------|:--------------|:-----------------------|
| `url-signing.enabled`    | Enable url-signing for GET requests or not     | Boolean                                     | `false`       |                        |
| `url-signing.algorithm`  | HMAC signing algorithm that signatures use     | `hmac_sha256`, `hmac_sha384`, `hmac_sha512` | `hmac_sha256` |                        |
| `url-signing.secret-key` | HMAC secret key used for validating signatures | String                                      | None          | URL_SIGNING_SECRET_KEY |

## Path Configuration Reference

By default, nothing is configured within `paths`. If nothing is configured, the default configuration below is used.

```hocon
paths {
  # Match everything greedily after /
  "/**" {
    lqip = []
    allowed-formats = [ png, jpg, jxl, webp, avif, gif, heic, pixels ]
    limits {
      max-width = 8192
      max-height = 8192
      max-pixels = 20MP
      max-pages = 20
      max-pixels-per-page = 1MP
    }
    transform {
      limits {
        max-width = 8192
        max-height = 8192
        max-pixels = 20MP
      }
      preprocessing {
        enabled = false
        # Preprocessing disabled by default
        # Populate with URL manipulation parameters i.e. w = 100, h = 200, r = 90, etc.
      }
      eager-variants = []
      on-demand-variant {
        mode = enabled
      }
      retention {
        cache {
          max-variants = 16
          access-score-half-life = 1h
        }
        expire {
          strategy = never
          ttl = [no default]
        }
      }
    }
    object-store {
      bucket = assets
    }
    upload-ruleset {
      default = accept
      accept-rules = []
      reject-rules = []
      modify-rules = []
    }
    delivery {
      strategy = service
      template {
        string = "http://localhost"
      }
      presigned {
        ttl = 30m
      }
    }
    cache-control {
      enabled = false
      max-age = "[no default]"
      s-maxage = "[no default]"
      visibility = "[no default]"
      revalidate = "[no default]"
      stale-while-revalidate = "[no default]"
      stale-if-error = "[no default]"
      immutable = false
    }
  }
}
```

### LQIP

```hocon
"/**" {
  lqip = []
}
```

| Property | Description             | Allowed Input            | Default |
|:---------|:------------------------|:-------------------------|:--------|
| `lqip`   | LQIP algorithms enabled | `blurhash`,  `thumbhash` | `[]`    |

### Allowed Formats

```hocon
"/**" {
  allowed-formats = [ png, jpg, jxl, webp, avif, gif, heic, pixels ]
}
```

| Property          | Description                                       | Allowed Input         | Default           |
| :---------------- | :------------------------------------------------ | :-------------------- | :---------------- |
| `allowed-formats` | Formats allowed for uploads and generated output. | List of `ImageFormat` | All image formats |

Raw pixel _uploads_ are unsupported. See [Raw Pixels](../concepts/pixels.md).

### Supplied Asset Content Limits

Supplied asset content limits constrain the image received from a multipart upload or URL source. Konifer checks these
limits before preprocessing and does not store content that exceeds them.

```hocon
"/**" {
  limits {
    max-width = 8192
    max-height = 8192
    max-pixels = 20MP
    max-pages = 20
    max-pixels-per-page = 1MP
  }
}
```

| Property                     | Description                                                     | Allowed Input                  | Default |
|:-----------------------------|:----------------------------------------------------------------|:-------------------------------|:--------|
| `limits.max-width`           | Maximum width of supplied content in pixels                     | Positive integer               | 8192    |
| `limits.max-height`          | Maximum height of supplied content in pixels                    | Positive integer               | 8192    |
| `limits.max-pixels`          | Maximum width multiplied by height for single-page content      | Positive pixel count (below)   | `20MP`  |
| `limits.max-pages`           | Maximum page or frame count for multi-page content              | Positive integer               | 20      |
| `limits.max-pixels-per-page` | Maximum width multiplied by height for each page or frame       | Positive pixel count (below)   | `1MP`   |

For single-page content, Konifer applies `max-pixels` and ignores `max-pixels-per-page`. For multi-page content, it
applies `max-pixels-per-page` and `max-pages` instead of `max-pixels`. Width and height limits apply to both.

Pixel counts can be exact counts, such as `20000000`, or strings with the case-insensitive units `P`, `KP`, `MP`, and
`GP`. These use decimal multipliers. Decimals are accepted when they resolve to a whole number of pixels; for example,
`8.2944MP` is 8,294,400 pixels. This format is also accepted by `transform.limits.max-pixels`.

See [Storing Assets](../concepts/Assets/storing-assets.md#supplied-content-limits) for usage guidance.

### Transform

#### Transformation Limits

Transformation limits constrain the final output dimensions of preprocessing, eager variants, and on-demand variants.
They do not constrain an original variant that is stored without preprocessing.

```hocon
"/**" {
  transform {
    limits {
      max-width = 8192
      max-height = 8192
      max-pixels = 20MP
    }
  }
}
```

| Property                      | Description                                     | Allowed Input                | Default |
|:------------------------------|:------------------------------------------------|:-----------------------------|:--------|
| `transform.limits.max-width`  | Maximum final output width in pixels            | Positive integer             | 8192    |
| `transform.limits.max-height` | Maximum final output height in pixels           | Positive integer             | 8192    |
| `transform.limits.max-pixels` | Maximum final output width multiplied by height | Positive pixel count         | `20MP`  |

Final dimensions include padding and reflect rotation. Konifer validates configured preprocessing and eager variants
when their output dimensions are known. If a missing dimension or automatic rotation depends on the source image, the
remaining limits are enforced after the transformation is normalized at runtime.

See [Supplied Asset Content Limits](#supplied-asset-content-limits) for accepted pixel-count formats. Supplied content
limits and transformation limits are independent: the former validate input, while the latter validate generated
output.

See [Transformation Limits](../concepts/Variants/overview.md#transformation-limits) for behavior and examples.

#### Preprocessing

```hocon
"/**" {
  transform {
    preprocessing {
      enabled = false
      # Preprocessing disabled by default
    }
  }
}
```

| Property                          | Description          | Allowed Input | Default |
|:----------------------------------|:---------------------|:--------------|:--------|
| `transform.preprocessing.enabled` | Enable preprocessing | Boolean       | `false` |

All [image transformation parameters](image-transformation-reference.md#parameter-reference) can be used directly
within the `preprocessing` block, as well as:

| Property                               | Description    | Allowed Input | Default |
|:---------------------------------------|:---------------|:--------------|:--------|
| `transform.preprocessing.clamp-height` | Maximum height | Integer       | None    |
| `transform.preprocessing.clamp-width`  | Maximum width  | Integer       | None    |

:::note
`height` and `width` take precedence over `clamp-height` and `clamp-width` respectively, if both are specified.
:::

#### Eager Variants

```hocon
"/**" {
  transform {
    eager-variants = []
  }
}
```

| Property                   | Description                                              | Allowed Input                                | Default |
|:---------------------------|:---------------------------------------------------------|:---------------------------------------------|:--------|
| `transform.eager-variants` | List of variant profiles to generate eager variants from | profiles names from `variant-profiles` array | None    |

#### On-demand Variant

```hocon
"/**" {
  transform {
    on-demand-variant {
      mode = enabled
    }
  }
}
```

| Property                           | Description                       | Allowed Input                         | Default   |
|:-----------------------------------|:----------------------------------|:--------------------------------------|:----------|
| `transform.on-demand-variant.mode` | On-demand variant generation mode | `enabled`, `profile_only`, `disabled` | `enabled` |

#### Variant Cache

```hocon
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
```

| Property                                               | Description                                                                                     | Allowed Input | Default |
|:-------------------------------------------------------|:------------------------------------------------------------------------------------------------|:--------------|:--------|
| `transform.retention.cache.max-variants`               | Maximum number of generated variants cached per asset. The Original Variant does not count.     | Integer > 0   | 16      |
| `transform.retention.cache.access-score-half-life`     | Time for an unused variant's access score to decay by half for PostgreSQL eviction ranking.     | Duration      | `1h`    |

Konifer keeps the generated variant that triggered the limit, then evicts existing variants with the lowest decayed
access scores. See [Variant Caching](../concepts/Variants/caching.md#eviction-policy) for eviction behavior and
configuration constraints.

#### Expiration

```hocon
"/**" {
  transform {
    retention {
      expire {
        strategy = never
        ttl = [no default]
      }
    }
  }
}
```

| Property                              | Description                                                                                                   | Allowed Input                    | Default    |
|:--------------------------------------|:--------------------------------------------------------------------------------------------------------------|:---------------------------------|:-----------|
| `transform.retention.expire.strategy` | The variant expiry strategy to use                                                                            | `never`, `ttl`, `idle`           | `never`    |
| `transform.retention.expire.ttl`      | The time-to-live (in `Duration` format) used in `idle` or `ttl` strategies. Ignored when strategy is `never`. | Duration e.g. `24h`, `7d`, `10m` | No default |

##### Duration

A duration is represented similarly to how Spring accepts a `Duration` property value. The time unit is appended to the
amount.

Units can be:

- s for seconds
- m for minutes
- h for hours
- d for days

:::note
Due to how expired variants are purged, expiration may be delayed by up to 1 minute after the configured TTL.
:::

### Object Store

```hocon
"/**" {
  object-store {
    bucket = assets
  }
}
```

| Property              | Description                                                                                                                                                        | Allowed Input     | Default  |
|:----------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------|:---------|
| `object-store.bucket` | Bucket to persist assets and variants in. This can be safely changed without de-referencing existing assets, however, existing assets are not moved to new bucket. | Valid bucket name | `assets` |

### Upload Ruleset

```hocon
"/**" {
  upload-ruleset {
    default = accept
    accept-rules = []
    reject-rules = []
    modify-rules = []
  }
}
```

| Property                                      | Description                                                                                                        | Allowed Input                 | Default  |
|:----------------------------------------------|:-------------------------------------------------------------------------------------------------------------------|:------------------------------|:---------|
| `upload-ruleset.default`                      | Decision to use when no configured accept or reject rule matches.                                                  | `accept`, `reject`            | `accept` |
| `upload-ruleset.accept-rules`                 | Rules that accept an upload when matched. Usually used with `default = reject`.                                    | List of upload rule objects   | `[]`     |
| `upload-ruleset.reject-rules`                 | Rules that reject an upload when matched. Usually used with `default = accept`.                                    | List of upload rule objects   | `[]`     |
| `upload-ruleset.modify-rules`                 | Rules that modify the asset when matched. These rules do not change the upload decision.                           | List of upload rule objects   | `[]`     |
| `upload-ruleset.modify-rules[].labels`        | Labels added to the stored asset when the rule matches. Rule labels override request labels that use the same key. | Map of label keys and values  | `{}`     |
| `upload-ruleset.*-rules[].rule`               | Name of a top-level rule definition to evaluate.                                                                   | Configured rule name          | None     |
| `upload-ruleset.*-rules[].violation-response` | Optional response message returned when a reject rule rejects an upload. Ignored for non-reject rules.             | String shorter than 200 chars | None     |

At startup, Konifer checks every reference against [Rule Definitions](#rule-definitions), including lists
skipped by the default action. An undefined reference reports the path, list, and zero-based position.

The same rule cannot appear in both `accept-rules` and `reject-rules` within a single upload ruleset.

Each label key must be non-blank and no longer than 128 characters. Each value must be non-blank and no longer than 256
characters. An asset can have at most 50 labels after labels from the upload request and matched label rules are merged.

Upload rulesets are path configuration, so a child path can override an inherited ruleset. See
[Upload Rules](../concepts/upload-rules.md) for examples and prompt ensemble guidance.

### Delivery

```hocon
"/**" {
  delivery {
    strategy = service
    template {
      string = "http://localhost"
    }
    presigned {
      ttl = 30m
    }
  }
}
```

The selected strategy resolves the URL returned by `link` and used as the `Location` header by `redirect`.

| Property                   | Description                                                                  | Allowed Input                              | Default            |
|:---------------------------|:-----------------------------------------------------------------------------|:-------------------------------------------|:-------------------|
| `delivery.strategy`        | How Konifer resolves delivery URLs                                           | `service`, `presigned`, `template`         | `service`          |
| `delivery.template.string` | URL for `template`; supports `{bucket}` and `{key}`                          | URL string                                 | `http://localhost` |
| `delivery.presigned.ttl`   | Time-to-live for URLs generated by the `presigned` strategy                  | Positive duration up to 7 days (`7d`)      | `30m` (30 minutes) |

The `service` strategy resolves to the selected entry's `/content` endpoint. `presigned` asks the configured object
store for a temporary URL and falls back to the service URL when the provider cannot generate one. `template` substitutes
the selected variant's stored bucket and key into the configured string.

### Cache Control

```hocon
"/**" {
  cache-control {
    enabled = false
    max-age = "[no default]"
    s-maxage = "[no default]"
    visibility = "[no default]"
    revalidate = "[no default]"
    stale-while-revalidate = "[no default]"
    stale-if-error = "[no default]"
    immutable = false
  }
}
```

| Property                 | Description                                           | Allowed Input                                     | Default |
|:-------------------------|:------------------------------------------------------|:--------------------------------------------------|:--------|
| `enabled`                | Whether the `Cache-Control` header should be returned | Boolean                                           | `false` |
| `max-age`                | Set the `max-age` descriptor                          | Integer `> 0`                                     |         |
| `s-maxage`               | Set the `max-age` descriptor                          | Integer `> 0`                                     |         |
| `visibility`             | Set the visibility of the cached asset                | `public`, `private`                               |         |
| `revalidate`             | Cache control revalidation                            | `must-revalidate`, `proxy-revalidate`, `no-cache` |         |
| `stale-while-revalidate` | Set the `stale-while-revalidate` descriptor           | Integer `> 0`                                     |         |
| `stale-if-error`         | Set the `stale-if-error` descriptor                   | Integer `> 0`                                     |         |
| `immutable`              | Whether to set the `immutable` descriptor             | Boolean                                           | `false` |
