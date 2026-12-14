# Offline text-model proof of concept

Test date: 2026-12-13
Status: Manual proof of concept; not a finished glasses assistant.

## Scope

Test whether a downloaded language model can answer a text prompt on a local Linux laptop with networking disconnected. This is a supporting experiment for Q-Vision, not a demonstration of glasses integration.

## Test environment

- Linux Mint 22.3 Xfce.
- Intel Core i7-8550U, 16 GiB RAM; CPU inference.
- Ollama with the locally downloaded model tagged `qwen3.5:4b`.
- Software and model identifiers are recorded from the setup conversation, not independently audited for this report.

## Procedure and observed result

The operator confirmed Wi-Fi was disconnected and Ethernet was unplugged before the test. The successful command was:

```sh
ollama run qwen3.5:4b "What is two plus two? Answer briefly."
```

The terminal displayed generated thinking output, followed by the final answer:

```text
Four.
```

The shell prompt returned afterward. The result was reviewed from an operator-provided photograph; the photograph is not included in this repository.

Earlier mistyped commands produced a registry lookup failure and an invalid-model-name error. After correcting the command, the model answered while networking remained disconnected according to the operator.

## What this establishes

A basic local text-inference request completed under the reported offline conditions. This is a narrow functional proof of concept, not a comprehensive privacy or security audit.

## Not yet established

- No packet capture or independent network-isolation audit was performed.
- No latency, memory-use, power-use, or sustained reliability benchmarks were recorded.
- Disabling generated thinking output has not been verified.
- Speech recognition, speech output, push-to-talk, and glasses integration have not been demonstrated by this test.
- Camera input was outside this test's scope.
- Glasses firmware, phone platform, and companion-app version are not established by this experiment.

## Privacy

This report intentionally excludes private workspace and device names, usernames, serial numbers, personal files, and screenshots. No glasses firmware modification or data-erasure operation is documented here.
