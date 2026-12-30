---
sidebar_position: 6
id: concepts-upload-rules
title: Upload Rules
sidebar_label: "Upload Rules"
---

Use upload rules to accept, reject, or label images based on their content. Both local SigLIP2 and OpenAI
Decisions support all three actions.

A rule definition describes what to look for and which provider to use. A path's upload ruleset tells Konifer
what to do when the rule matches. For example, you can require screenshots for bug reports, reject them from
a photo gallery, and label them in a shared media library.

## Rule Definitions

Choose **one** of the following definitions for `screenshot` and add it at the top level of `konifer.conf`.
Either definition works with every [upload ruleset](#upload-rulesets) below. You can also use different
providers for different rules on the same path.

Upload rules work with the [Rule Evaluation API](rule-evaluation.md#enabling-the-api) disabled.

### Local SigLIP2

[Install the model files](#installing-model-files) and describe what a screenshot looks like. Konifer runs
SigLIP2 on your server and uses the highest score from the descriptions. The rule matches if any description
scores `0.7` or higher.

```hocon
rule-definitions {
  screenshot {
    provider = local
    prompts = [
      "a screenshot of a mobile app",
      "a screenshot of a desktop application",
      "a screenshot of a web browser"
    ]
    threshold = 0.7
  }
}
```

If you omit `provider`, Konifer uses `local`.

### OpenAI Decisions

[Set `OPENAI_API_KEY` on the server](../operate/deployment.md#rule-providers), choose a model, and ask one
yes/no question. The rule matches if OpenAI returns a probability of `0.5` or higher for yes.

```hocon
rule-definitions {
  screenshot {
    provider = openai
    model = gpt-6-luna
    prompts = ["Is this image a screenshot?"]
    threshold = 0.5
  }
}
```

Konifer sends a copy of the image to OpenAI for evaluation, even if the ruleset ultimately rejects the upload.
See [what goes to OpenAI](rule-evaluation.md#what-goes-to-openai) and [costs and timeouts](../operate/deployment.md#costs-and-timeouts).

## Upload Rulesets

Add an `upload-ruleset` under a path in `paths`. Refer to the rule by name. If you switch providers later,
you can keep the same rulesets and [test the new threshold](#thresholds).

### Accepting Matched Uploads

To require a screenshot for a bug report, reject uploads by default and add `screenshot` to `accept-rules`.

```hocon
paths {
  "/bug-reports/**" {
    upload-ruleset {
      default = reject
      accept-rules = [
        { rule = screenshot }
      ]
    }
  }
}
```

### Rejecting Matched Uploads

To keep screenshots out of a photo gallery, accept uploads by default and add `screenshot` to `reject-rules`.

```hocon
paths {
  "/gallery/**" {
    upload-ruleset {
      default = accept
      reject-rules = [
        {
          rule = screenshot
          violation-response = "Please upload a photograph instead of a screenshot."
        }
      ]
    }
  }
}
```

Konifer returns the matched reject rules' `violation-response` messages, joined if several match. Without a custom
response, Konifer returns its default rejection message.

### Labeling Matched Uploads

Use `modify-rules` with either default action. This media library accepts all images and adds the label
`category = screenshot` to screenshots.

```hocon
paths {
  "/media/**" {
    upload-ruleset {
      default = accept
      modify-rules = [
        { rule = screenshot, labels = { category = screenshot } }
      ]
    }
  }
}
```

Konifer only labels accepted uploads. If the upload already has a `category` label, the rule replaces its value.
Use distinct keys across label rules. Conflicting values depend on evaluation order.

## Handling errors

Rule names are case-insensitive. At startup, Konifer checks for duplicate definitions and verifies every
reference in all three lists, even if the current default skips a list. A child path can change that default.

If a ruleset rejects an image, Konifer returns `400 ASSET_REJECTED`. If a provider cannot evaluate a rule,
Konifer stops the upload, even for a label rule. See [Rule evaluation failures](../reference/api/errors.md#rule-evaluation-failures).

## Thresholds

Raise a threshold to reduce false matches or lower it to catch missed matches. Test each rule again if you
change the provider, model, or wording.

Use the [Rule Evaluation API](rule-evaluation.md) to test without storing assets or changing active upload rules.
The [Joshua tree example](rule-evaluation.md#example-joshua-tree-detection) includes real images and per-prompt scores.

The thresholds in this guide's configuration examples are illustrative. Validate them against your own images before
using them to accept or reject uploads.

### OpenAI Questions

Ask about one visible feature at a time. If photos of computer monitors also match the screenshot rule,
try `Is this a direct screen capture from a phone or computer?`

### Prompt Ensembles

For local SigLIP2 rules, a prompt ensemble covers several descriptions of the same content.
Konifer uses the highest score, so one broad prompt can cause false matches.

To write an ensemble:

- Start with a few focused prompts. You can use up to 100 per definition.
- Describe visible content and its common variations. Avoid assumptions about intent or policy labels.
- Write prompts that complete `This is a photo of ...`; Konifer adds this prefix before embedding them.
- Test with matching, non-matching, and borderline images before expanding the ensemble.

For an LLM-generated draft, use a request like this and review the output:

```text
Write 8 image classification prompts for [content category].
Describe visible content and common variations, without policy labels or assumptions about intent.
Each prompt must complete: This is a photo of [prompt].
```

:::note
Konifer caches prompt embeddings. A persistent datastore lets Konifer reuse them across restarts.
:::

## Installing Model Files

Download the SigLIP2 ONNX model pack with the script in the [Konifer repository](https://github.com/dmaiken/konifer/tree/main/scripts):

```bash
./scripts/download-siglip2-models.sh
```

:::note
Set `HF_TOKEN` for authenticated Hugging Face downloads.
:::

The script creates:

```text
models/siglip2-base-patch16-224/
  vision_model.onnx
  text_model.onnx
  tokenizer.json
```

Mount the generated directory into the Konifer container at the expected path:

```yaml
# docker-compose.yml
volumes:
  - ./models/siglip2-base-patch16-224:/app/models/siglip2-base-patch16-224:ro
```

Pin a Hugging Face revision for reproducible deployments:

```bash
./scripts/download-siglip2-models.sh --revision <hugging-face-revision>
```
