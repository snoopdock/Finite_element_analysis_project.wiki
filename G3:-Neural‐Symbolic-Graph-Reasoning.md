# Neural-Symbolic Graph Reasoning: Impact on G3 Architecture

## Overview

Neural-symbolic research influenced G3 by reinforcing separation between
learned inference and symbolic verification.

## Core Principle

A learned model may generate hypotheses.

A symbolic system must verify claims.

## Architectural Consequence

The repository separates:

## Candidate Layer

Contains:

-   inferred relations;
-   model suggestions;
-   similarity results.

## Canonical Layer

Contains:

-   verified entities;
-   validated relations;
-   accepted knowledge.

## Why This Matters

Without this separation:

    Prediction
       |
       v
    Fact

would create unverifiable knowledge.

The correct flow:

    Prediction
       |
       v
    Candidate
       |
       v
    Verification
       |
       v
    Fact

## Future Work

Possible future components:

-   embeddings;
-   graph neural networks;
-   semantic similarity;
-   anomaly ranking.

These remain advisory systems unless verified.
