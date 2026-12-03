---
title: "Load-Testing a Voice Agent"
date: 2026-12-04
slug: load-testing-a-voice-agent
readTime: 4
draft: false
tags: ["systems", "llm"]
description: "How many people can talk to a voice agent at once before it stops sounding like a person? Sustained, per-stage load testing of 100 concurrent calls."
---

> How many people can talk to a voice agent at once before it stops sounding like a person?

For a chatbot, slow means a spinner. For a voice agent, slow means silence on a phone line, and people hang up on silence. So the number that matters under load isn't throughput. It's how long a caller waits to hear something.

## What one call costs

A call isn't a request. It's a long-lived session that keeps three models busy and talks to the backend throughout:

```
 caller ──► VAD ──► speech-to-text ──► LLM ──► text-to-speech ──► caller
                                        │
              start: load the script    │   during: tool calls   end: transcript + outcome
                        ▲               ▼                             │
                        └────────── backend ◄─────────────────────────┘
```

A hundred concurrent calls means a hundred open audio sessions and hundreds of model connections, all holding state for minutes.

## The harness

Synthetic callers join a call as the candidate, speak scripted answers and time what comes back:

```
 runner: N processes × 10 callers
   per caller: start call ─► wait for first word ─► answer ─► wait for reply ─► … ─► hang up
   ▼
 per-process metrics ─► merge with agent logs ─► p50 / p90 per stage
```

Two choices did most of the work:

- **Sustained, not burst.** Keep N calls alive for ten minutes, starting a new one whenever one ends. Latency that holds at minute ten is a capacity answer. Latency that holds at minute one is a demo.
- **Per stage, not end to end.** First word, reply time, LLM time-to-first-token and TTS latency are separate numbers. "p90 is 4 s" is a complaint. "LLM 0.55 s, TTS 0.12 s, the rest is turn-taking" is a plan.

## The load generator is a system under test

Real-time audio is hard to fake at scale. Three things look exactly like platform failures and aren't:

- **Frame rate vs. one Python thread.** 20 ms audio frames at 25 callers is ~2,500 callbacks a second in one interpreter. The kernel drops UDP packets (`netstat -s -p udp`, "dropped due to full socket buffers") and the symptom is "the agent spoke, the caller heard nothing". Use 100 ms frames and ~10 callers per process.
- **The network path.** A VPN in front of WebRTC breaks signalling in ways that look like server timeouts. Relay media over TURN or take the VPN out.
- **Lockstep calls.** Identical script lengths mean calls start, end and restart together, turning a steady 100 into bursts. Add jitter to call length.

Check the generator's CPU, UDP drops and network path before reading anything as a platform result.

## Find the limit you don't own

With a clean generator, the ceilings that showed up weren't CPU or memory:

- **Connection caps on hosted inference.** Model gateways cap concurrent connections per model, and TTS can hold more than one connection per call. At default limits that ceiling sat at about a third of our target. It only shows up under sustained load.
- **Cold scale-out.** Autoscaling works, but a call that lands on a replica that's still starting waits seconds for its first word. For voice, keep a warm minimum.

## The result

100 concurrent calls, sustained for 10 minutes:

| Metric | Result |
|---|---|
| Calls completed | 662, 0 failures |
| First word (p50 / p90) | 2.10 s / 2.57 s |
| Reply latency (p50 / p90) | 2.47 s / 3.97 s, flat throughout |
| LLM time to first token | 0.55 s |
| TTS latency | 0.12 s |
| Agent replicas | 7 → 13, autoscaled |

The calls sound fine at 25 either way. Only the numbers tell you whether they'll still sound fine at 100.
