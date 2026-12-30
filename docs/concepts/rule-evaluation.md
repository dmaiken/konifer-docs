---
sidebar_position: 7
id: concepts-rule-evaluation
title: Rule Evaluation
sidebar_label: "Rule Evaluation"
---

Use rule evaluation to ask questions about an image. For each rule, Konifer returns a score and tells you whether
the score meets the threshold you set.

The Rule Evaluation API is useful for two related workflows:

- Test and tune rule definitions against representative images before adding them to an
  [upload ruleset](upload-rules.md).
- Classify images directly without storing them as Konifer assets.

Evaluating an image does not store the image, create an asset, or apply an upload ruleset. The definitions in the request
are evaluated directly and do not need to exist in the global `rule-definitions` configuration.

## How Evaluation Works

Choose a provider for each definition. You can use both providers in one request.

| Provider          | What to supply                                                      | How Konifer scores the rule                                      |
|-------------------|---------------------------------------------------------------------|------------------------------------------------------------------|
| `local` (default) | One or more descriptions, such as `a Joshua tree`                   | SigLIP2 runs on your server. The highest prompt score wins.      |
| `openai`          | One yes/no question, such as `Does this photograph contain a tree?` | OpenAI Decisions returns the probability that the answer is yes. |

For either provider, `matched` is `true` when the score meets or exceeds the threshold. Once a rule works well on
your test images, use the same provider, model, prompts, and threshold in [Upload Rules](upload-rules.md).

### What goes to OpenAI

When you use `openai`, Konifer sends the rule names, questions, and a copy of the image to OpenAI. This also
applies to images you supply by URL or S3 ARN. Konifer uses the first frame or page, applies the image orientation,
and scales the copy down as needed to fit within 1536 × 1536 pixels. It removes embedded metadata, including GPS
tags. Anything visible in the image is still visible to OpenAI.

## Tuning a Rule Definition

Try images that should match, images that should fail, and a few borderline cases. Tune each provider separately.
A SigLIP2 score of `0.7` does not mean a 70% probability. For OpenAI, start with a question about something you can
see in the photo. Try more specific wording if the answer depends on context.

As you review the results:

- For SigLIP2, remove prompts that score highly for unrelated images and add descriptions of missed variations.
- Raise the threshold to reduce false matches.
- Lower the threshold to reduce missed matches.
- Tune each definition independently because different visual concepts produce different score ranges.

For guidance on writing prompt ensembles, see [Prompt Ensembles](upload-rules.md#prompt-ensembles).

### Example: Joshua Tree Detection

Define a `joshua-tree` rule with three prompts and a threshold of `0.7`. Save this request metadata as
`joshua-tree-definition.json`:

```json
{
  "definitions": [
    {
      "name": "joshua-tree",
      "prompts": [
        "a joshua tree",
        "a tree",
        "joshua tree national park"
      ],
      "threshold": 0.7
    }
  ]
}
```

Download the photo using the link below and save it as `joshua-tree-original.jpg` in the same folder, then evaluate it.
The `<` form syntax reads the metadata file as a text field:

```bash
curl --fail-with-body \
  --request POST \
  'http://localhost:8080/rule-evaluations' \
  --form 'metadata=<joshua-tree-definition.json;type=application/json' \
  --form 'asset=@joshua-tree-original.jpg;type=image/jpeg'
```

Repeat the request with the squirrel photo to compare a non-matching image against the same definition.
Konifer returned these results from the configured SigLIP2 model, rounded to six decimal places:

<div className="doc-images doc-images--comparison">
  <figure className="doc-image">
    <img src="/image-examples/rule-evaluation/joshua-tree-original.jpg"
      alt="Joshua tree with spiky leaves among desert rocks beneath a cloudy sky"
      width="800" height="602" loading="lazy" decoding="async" />
    <figcaption>
      <a href="/image-examples/rule-evaluation/joshua-tree-original.jpg" download="joshua-tree-original.jpg">
        Joshua tree photo
      </a>
      · Score 0.956054 · Matched
    </figcaption>
  </figure>
  <figure className="doc-image">
    <img src="/image-transformations/sources/squirrel-original.jpg" alt="Squirrel resting on a branch beside a tree trunk"
      width="1536" height="1024" loading="lazy" decoding="async" />
    <figcaption>
      <a href="/image-transformations/sources/squirrel-original.jpg" download="squirrel-original.jpg">Squirrel photo</a>
      · Score 0.000534 · No match
    </figcaption>
  </figure>
</div>

| Prompt                       | Joshua tree score | Squirrel score |
|:-----------------------------|:------------------|:---------------|
| `a joshua tree`              | 0.956054          | 0.000012       |
| `a tree`                     | 0.016330          | 0.000534       |
| `joshua tree national park`  | 0.844172          | 0.000014       |

Konifer uses each image's highest prompt score. The Joshua tree photo exceeds `0.7`, so `matched` is `true`. The squirrel
photo falls below it, so `matched` is `false`. Inspect the full responses for the
[Joshua tree](/image-examples/rule-evaluation/joshua-tree-joshua-tree-response.json) and
[squirrel](/image-examples/rule-evaluation/squirrel-joshua-tree-response.json).

The specific prompts score higher for the Joshua tree photo than the broad `a tree` prompt. Test each prompt against
representative images; related descriptions can produce different scores. Raising the threshold above `0.95605449`
would miss this tree photo without changing its score. Validate your threshold on more images before using it in an
[upload ruleset](upload-rules.md), which applies match decisions to uploads.

## Supplying Images

The API accepts an image URL or S3 object ARN in a JSON request, or image bytes in a multipart request. URL sources
must use a host listed in `source.url.allowed-domains`; S3 sources require server credentials with read access.
External downloads and multipart uploads also use their respective `source` size limits.

You can evaluate up to 10 definitions per request. Each local definition accepts up to 100 prompts.
Each OpenAI definition accepts one question.

See the [Rule Evaluation API reference](../reference/api/rule-evaluation.mdx) for request and response
formats.

## Enabling the API

The Rule Evaluation API is disabled by default and must be enabled explicitly:

```hocon
api {
  rule-evaluation {
    enabled = true
  }
}
```

This configuration allows local evaluation. To allow OpenAI, set `providers = [openai]` or
`providers = [local, openai]` inside `rule-evaluation`. See [Deployment](../operate/deployment.md#rule-providers)
for the prerequisites.

:::caution
Callers can submit their own images and questions. OpenAI requests can incur charges. Restrict access to trusted
clients and apply rate limits before enabling OpenAI on this endpoint.
:::

### Try both providers

Enable both providers and save the following as `tree-rules.json`. Use the
[Joshua tree photo](#example-joshua-tree-detection) from the local example above.

```json
{
  "definitions": [
    {
      "name": "joshua-tree",
      "prompts": ["a joshua tree"],
      "threshold": 0.7
    },
    {
      "name": "contains-tree",
      "provider": "openai",
      "model": "gpt-6-luna",
      "prompts": ["Does this photograph contain a tree?"],
      "threshold": 0.5
    }
  ]
}
```

```bash
curl --fail-with-body \
  'http://localhost:8080/rule-evaluations' \
  --form 'metadata=<tree-rules.json;type=application/json' \
  --form 'asset=@joshua-tree-original.jpg;type=image/jpeg'
```

Look for `joshua-tree` and `contains-tree` in the results. The first rule looks for a particular kind of tree.
The second asks about any tree, so a photo of a pine could match only the second rule.

## Handling errors

If any rule fails to evaluate, the whole request fails. A successful response with `matched: false` means the
image scored below the threshold. Use the response `code` to identify the cause of a failed request.
See [Error Responses](../reference/api/errors.md) for the codes and HTTP statuses.
