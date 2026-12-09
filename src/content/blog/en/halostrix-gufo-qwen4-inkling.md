---
title: 'Two models, one GPU and no fighting: Gufo returns to my Strix Halo'
description: 'A month ago I kicked Gufo off my server. Today it serves Qwen4 and Inkling at once, both with vision, and Qwen4 finds a fact hidden in 165,000 tokens. What I changed so they can live together without stepping on each other.'
lang: 'en'
translationKey: 'halostrix-gufo-qwen4-inkling'
slug: 'gufo-qwen4-inkling-vision-strix-halo'
pubDate: '2026-12-09T10:00:00+01:00'
tags: ['experiment', 'local-ai', 'amd', 'strix-halo', 'gufo', 'halogen', 'npu', 'llama-swap', 'docker', 'qwen', 'inference', 'vision']
category: 'ai'
kind: 'Experiment · Inference'
experimentCategory: 'inference'
draft: false
---

This morning I handed Qwen4 a **165,000-token** text, roughly a long novel, with a fact hidden on the first page. It found it. It read the whole thing at about 3,000 tokens per second, on a mini PC sitting on my desk, with a different model loaded right next to it on the same GPU.

The funny part is that a month ago, in the [Halogen 0.20 post](/en/blog/halogen-020-npu-maintenance-strix-halo/), I wrote very seriously that I had kicked Gufo off the server: "in production, less toy variety and more stability for the workhorse". Well, Gufo is back. With two models.

This is how I went back on my word in four weeks without the server noticing.

## The problem was never Gufo

What bothered me in November was not the engine, it was the cohabitation. Gufo and Halogen shared the GPU with no rules, and a stray request could evict Flash-Next from memory to load a model I no longer even used. On a server my agents rely on all day, that is unacceptable.

Two things happened in December. Two models I was eager to try locally came out, **Qwen4-35B-A3B** and **Inkling 2 Mini**. And I realized what I needed was not fewer models, but traffic rules.

## House rules

Everything goes through the same gateway, llama-swap, and it now has four tenants with clear rules:

- **Qwen4 and Inkling live together on the GPU.** They load on their own when the server boots. Qwen4 with a 256k context and six sessions; Inkling with 128k and two.
- **Halogen is exclusive.** Flash-Next is still my workhorse, but now I switch it on on purpose from the panel. When it comes in, the other two leave. When they come back, it leaves. Never by accident.
- **Autocomplete lives on the CPU.** A tiny 0.5B-parameter Qwen2.5-Coder that never touches the GPU, so the editor never notices which big model happens to be loaded.
- **The NPU keeps doing the dirty work**: embeddings, reranking, quick decisions and, since November, a small Qwen3.5-2B for suggestions.

The control panel (Halo Control, in Cockpit) now has a load and an unload button per model, and each one checks with a real inference that the change worked. A model showing up in the list does not mean it is ready; I learned that one the hard way.

## It took 35 more GiB

In the previous post I bragged that Halogen did not need the model to fit in the GTT, the memory Linux lets the GPU use. With two Gufo models at once, it does: Qwen4 takes about 39 GiB and Inkling about 33, and together they do not fit in the 61 GiB I had.

So I raised the limit to **96 GiB**. It is a kernel parameter and a reboot; the interesting part is the rollback plan, where order matters. First the gateway goes back to a single model on the GPU, and only then is the limit lowered. The other way round, the server would boot trying to fit two models where they no longer fit.

With both loaded and serving eight requests at once, there were still about 47 GiB of RAM free for the system.

## Now they can see

Until today, if an agent sent Qwen4 or Inkling a screenshot, it got a polite *model does not support image input*. The vision projectors were downloaded, but nobody was handing them to the engine. One flag later, both describe images.

A heads-up if you set this up at home: Gufo does not accept URLs from your local network, only public URLs or the image embedded as base64. Send it as base64 and you are done.

## The test that put my mind at rest

I also upgraded to **Gufo 0.41.0**, and not on a whim: the previous version had a bug right around 125,000 tokens. With a model configured for 256k, that was no minor detail.

Hence the novel test. Past 125k, on the new version, it retrieved the fact hidden at the start. On top of that, Qwen4 now uses a small draft model (DFlash2) that guesses tokens ahead so the big one only has to confirm them. The answers are the same; they just arrive sooner.

As always, Docker images and weights are pinned to exact versions. The system updates itself on Sundays; the inference engines, never without my say-so.

## What I still do not know

So I do not sell you more than I measured:

- I have not tested sustained load with real agents, only short bursts.
- I have not filled the contexts to the limit across every session at once.
- I have not measured whether the DFlash2 drafter beats the built-in MTP on my own prompts.
- I do not know yet whether the Qwen3.5-2B on the NPU suggests anything useful.

## The moral

In November I removed models to gain stability. In December I put them back, but with rules. It turns out the problem is rarely having too many things on the server. The problem is anyone being able to kick anyone else out.

Right now the Strix Halo has two vision-capable models ready for my agents, one with a 256k context, an autocomplete living in its own little world, and Flash-Next one click away. The workhorse is still in the stable; it just shares it now, and everyone has their own door.

The full numbers, tests and rollback procedure are in the [HalostrixLab repository](https://github.com/jmanuelcorral/halostrixlab), in `docs/en/gufo-qwen4-inkling-deployment.md`.
