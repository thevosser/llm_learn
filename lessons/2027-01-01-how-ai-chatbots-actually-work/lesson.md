---
topic_id: how-ai-chatbots-actually-work
type: concept
title: "How a Chatbot 'Thinks': Predicting the Next Word"
hook: "An AI chatbot doesn't look up the answer - it predicts, one piece of a word at a time, what a good answer would look like."
category: ai-101
---

## The concept

Strip away everything else, and an LLM does one thing on repeat: given
the text so far, predict the single most likely next "token" (roughly,
a word or a word-fragment), add it to the text, and repeat. A reply that
looks like a whole, coherent paragraph was actually built one small
piece at a time, each piece chosen based on everything written before
it - your question included.

"Most likely" comes from patterns in an enormous amount of training
text: if a huge number of documents follow "the capital of France is"
with "Paris," the model learns that pattern extremely strongly. It
isn't storing a fact labeled "capital of France = Paris" in a lookup
table anywhere - it's reproducing a pattern so well-worn in its training
data that the prediction is, for all practical purposes, as reliable as
a fact.

That's also exactly where the limits come from. For well-documented,
frequently-repeated facts, next-word prediction is remarkably reliable.
For rare facts, recent events past its training cutoff, or oddly-specific
questions, the model still predicts *something* fluent and
confident-sounding - it has no separate "I don't actually know this"
signal built in. The fluency of the output and the accuracy of the
output are two different things that happen to usually line up, but
don't always.

## Try this

Watch the same idea happen at two different scales - one word fragment,
then a whole reply, each one built the same way:

<!-- interactive.js renders here -->

## Why it matters

This is the single idea that explains the most confusing thing about AI
chatbots: why they can be remarkably right most of the time and
occasionally, confidently, completely wrong - covered directly in the
next lesson. It's also the reason getting-good-results-from-ai works the
way it does: since every reply is built from the patterns in the text
you gave it, a clearer, more specific question is feeding the prediction
better material to build from.
