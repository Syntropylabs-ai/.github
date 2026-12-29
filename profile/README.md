<p align="center">
  <a href="https://syntropylabs.ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-horizontal-dark.svg">
      <img src="assets/logo-horizontal-light.svg" alt="SyntropyLabs" width="320">
    </picture>
  </a>
</p>

<p align="center">Observability and evaluation for LLM applications and agents</p>

<p align="center">
  <a href="https://app.syntropylabs.ai"><strong>Open console</strong></a> ·
  <a href="https://syntropylabs.ai/docs">Documentation</a> ·
  <a href="https://syntropylabs.ai">Website</a> ·
  <a href="mailto:founder@syntropylabs.ai">Contact</a>
</p>

<p align="center">
  <a href="https://pypi.org/project/syntropylabs-evalkit/"><img alt="EvalKit on PyPI" src="https://img.shields.io/pypi/v/syntropylabs-evalkit?label=Python&color=3776AB"></a>
  <a href="https://www.npmjs.com/package/syntropylabs-evalkit"><img alt="EvalKit on npm" src="https://img.shields.io/npm/v/syntropylabs-evalkit?label=TypeScript&color=3178C6"></a>
  <a href="#evalkit-sdks"><img alt="SDK license Apache 2.0" src="https://img.shields.io/badge/SDK_license-Apache_2.0-238636"></a>
</p>

SyntropyLabs records what happens during a request to your agent. Open a trace to see which tools the agent called, what they returned, and what the model told the user. You can save a failed request to a dataset and run it again when you change the prompt or model.

[Python](#python) · [TypeScript](#typescript) · [Debugging an agent](#debugging-an-agent) · [Coding agents](#coding-agents) · [SDK repositories](#evalkit-sdks)

## Quickstart

Copy your development key from **Settings → This project → Environments** in the [console](https://app.syntropylabs.ai). Set `EVALKIT_SUBSCRIPTION_KEY` and `OPENAI_API_KEY` in your shell.

Each example makes one OpenAI request. Call `init()` before importing the OpenAI client so EvalKit can instrument it. The scripts call `flush()` before exiting because EvalKit sends traces in batches.

### Python

```bash
python -m pip install syntropylabs-evalkit openai
```

Save as `trace_demo.py` and run `python trace_demo.py`.

```python
import os
import evalkit

evalkit.init(
    subscription_key=os.environ["EVALKIT_SUBSCRIPTION_KEY"],
    service_name="support-agent",
    environment="development",
)

from openai import OpenAI

try:
    response = OpenAI().chat.completions.create(
        model="gpt-4o",
        messages=[{
            "role": "user",
            "content": "Order 4821 already shipped. Explain why it can't be cancelled.",
        }],
    )
    print(response.choices[0].message.content)
finally:
    evalkit.flush()
```

In a FastAPI app, add the [middleware](https://syntropylabs.ai/docs/quickstart) after creating the app. Calls that would otherwise appear as separate traces will show up under the same HTTP request.

```python
from evalkit import EvalKitMiddleware

app.add_middleware(EvalKitMiddleware)
```

### TypeScript

```bash
npm install syntropylabs-evalkit openai
npm install --save-dev tsx
```

Save as `trace-demo.mts` and run `npx tsx trace-demo.mts` in Node.js.

```ts
import evalkit from "syntropylabs-evalkit";

const key = process.env.EVALKIT_SUBSCRIPTION_KEY;
if (!key) throw new Error("Set EVALKIT_SUBSCRIPTION_KEY");

evalkit.init({ subscriptionKey: key, serviceName: "support-agent" });

const { default: OpenAI } = await import("openai");

try {
  const response = await new OpenAI().chat.completions.create({
    model: "gpt-4o",
    messages: [{
      role: "user",
      content: "Order 4821 already shipped. Explain why it can't be cancelled.",
    }],
  });
  console.log(response.choices[0].message.content);
} finally {
  await evalkit.flush();
}
```

### Check the trace

In the console, select your development environment and open [Traces](https://syntropylabs.ai/docs/traces). Filter by `support-agent`. The latest trace should contain the prompt about order 4821 and the model's reply. Expand the model call to see token usage and estimated cost.

## Debugging an agent

The quickstart passes the order status directly to the model. A support agent would usually get that information from an order service. Here's an example of a failed cancellation.

```mermaid
sequenceDiagram
    participant C as Customer
    participant A as Support agent
    participant T as Order service
    C->>A: Cancel order 4821
    A->>T: cancel_order(4821)
    T-->>A: Rejected (already shipped)
    A-->>C: Your order has been cancelled.
```

The agent called the right tool with the right order ID. To find out why it still confirmed the cancellation, open the next model call in the trace. Did the prompt include the rejection?

- If the rejection is missing, check how your application passes tool results back to the model.
- If the model saw the rejection, check what the prompt tells it to do when a cancellation fails.

### Testing the fix

Save the trace to a [dataset](https://syntropylabs.ai/docs/datasets). Include a successful cancellation too. Otherwise a prompt that always refuses to cancel orders could pass the test.

| Order service result | Expected reply |
| --- | --- |
| Cancelled | Confirm the cancellation. |
| Already shipped | Explain why the order couldn't be cancelled. |
| Timeout | Tell the customer the cancellation is unconfirmed. |

Run both prompt versions on the same dataset and [compare the results](https://syntropylabs.ai/docs/evaluations). If your agent returns a structured `cancelled` field, a code evaluator can check it against the service response. For free text, give an [LLM judge](https://syntropylabs.ai/docs/evaluators) the tool result and ask whether the reply claims the cancellation succeeded.

You can use that check in CI to block a release if the agent confirms a rejected cancellation. An online evaluation rule can flag the same mistake in production.

### Testing a conversation

What if the customer has two open orders and says “cancel my order”? The agent needs to ask which one. A single input and expected answer only cover the first turn.

In [Simulations](https://syntropylabs.ai/docs/simulations), give a synthetic customer the goal of cancelling order 4821. Have them share the order ID only if asked. Run the scenario against a test instance with both orders present and check which order the agent actually cancels.

For [voice agents](https://syntropylabs.ai/docs/voice), simulated callers connect over WebSocket. You can listen to the recording and check where the agent interrupted the caller or took too long to respond.

## Coding agents

The Python SDK includes an `evalkit` CLI that configures coding agents to send telemetry to SyntropyLabs. It supports Claude Code, Codex, Gemini CLI, Cursor, Windsurf, and OpenCode.

For Claude Code, run this in a shell with your environment key set.

```bash
evalkit coding install --vendor claude-code --key "$EVALKIT_SUBSCRIPTION_KEY"
```

## EvalKit SDKs

EvalKit is the open-source instrumentation SDK for SyntropyLabs. Both SDKs are licensed under Apache 2.0.

| SDK | Source | Package | Reference |
| --- | --- | --- | --- |
| Python | [evalkit_sdk_py](https://github.com/Syntropylabs-ai/evalkit_sdk_py) | [PyPI](https://pypi.org/project/syntropylabs-evalkit/) | [Python docs](https://syntropylabs.ai/docs/sdk/python) |
| TypeScript | [evalkit_sdk_ts](https://github.com/Syntropylabs-ai/evalkit_sdk_ts) | [npm](https://www.npmjs.com/package/syntropylabs-evalkit) | [TypeScript docs](https://syntropylabs.ai/docs/sdk/typescript) |

Tracing and cost views are available on every plan. Access to datasets, simulations, and evaluations depends on your [plan](https://syntropylabs.ai/docs).

## Roadmap

Optimize is planned for a future release.

## Contributing

Open an issue or pull request in the [Python](https://github.com/Syntropylabs-ai/evalkit_sdk_py) or [TypeScript](https://github.com/Syntropylabs-ai/evalkit_sdk_ts) repository. For bugs, include the SDK version, runtime, and a minimal example with keys and customer data removed.

For product questions, email [founder@syntropylabs.ai](mailto:founder@syntropylabs.ai).
