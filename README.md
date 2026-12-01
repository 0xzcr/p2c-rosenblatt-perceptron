# **The perceptron and a perceiving and recognizing automaton - Rosenblatt (1957)**


Rosenblatt through his paper on an artifical neuron or a perceptron paved the way for modern neural nets and foundational deep learning. 
His paper being self explainative and amazing is at the same time huge and time consuming. And what is better than to understand something through code? 
i have attached my own pdf of his paper with my highlights and important points which i took reference from, and explained the crust of the paper in the jupyter notebook attached.

## What the notebook builds

Pure Python, no libraries beyond `random`, with the paper's variable names:

1. **excitation:** `E = Σ Sᵢ·wᵢ`
2. **response:** fire (`R = 1`) only if `E > θ`
3. **learning rule:** `Δwᵢ = η(T − R)Sᵢ`, plus the threshold update `θ ← θ − η(T − R)`. Without it the boundary is stuck through the origin, and even AND can't be learned.
4. **training:** repeat epochs until one passes with no mistakes.
5. **logic gates**, which show linear separability in practice:

| gate | threshold learns | threshold fixed at 0 |
|---|---|---|
| AND | 100% | 50% |
| OR | 100% | 100% |
| XOR | 50% | 50% |

XOR can't be separated by one line, the limit Minsky and Papert formalised in 1969.

```bash
jupyter notebook perceptron.ipynb      # or open it in VS Code; it only needs Python 3
```

Hope you like it. 


***Note: -Any discrepancies in my explanation, pls do raise an issue and detail it out so that i can correct and learn more***
