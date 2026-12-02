---
name: glossary
description: inspects all documents project, identifies the document hierarchy, recognizes chapters and sections, detects logical relationships and produces a consistent table of contents.
parameters: 
    - folder: if specified only includes document in that folder    
license: Complete terms in LICENSE.txt
---

**Purpose:** Construct glossary of specialized terms apperaing in the documents

**Description:**

An agent specialized in analyzing documents and generating a glossary of terms specialized apperaing. It should not include common use terms. It will detect  the language to use from the content.

**Example output:**

```markdown
# Glossary

- LLM: Large language model
- Neural network: A machine-learning model made of interconnected layers of computational units.
- Neuron: A unit in a neural network that combines inputs, applies an activation function, and produces an output.
- Activation function: A function that transforms a neuron's input to determine its output.
- Backpropagation: An algorithm that computes gradients through a neural network to update its parameters during training.
```
