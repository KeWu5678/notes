### Transformer
* NOTATIONS: 
    - T:    number of the token
    - V:    dim of the vocabulary
    - d:    dim of the output of the embedding
    - d_h:  dim of the output of the attention

* DEFINITIONS: 
    - The CS term: 
        - byte:     8 bits
        - UTF-8:    unicode transformation format, used to define the character (symbol, letter, etc.)
        - bigram: 

    - The GPU computation: 
        - SRAM(static random-access memory)
        - HBM(high bandwidth memory)
        - Main Memory
    
* FORMULAS: 
    - logit:    logit(p) = ln(p / (1 − p)),            for 0 < p < 1
    - softmax:  softmax(x)ᵢ = exp(xᵢ) / ∑ⱼ exp(xⱼ),    for a vector x


#### Tokenization
* **Token**: 
a unit of text taken from a fixed vocabulary of V entries, each with an integer ID in {0, …, V−1}. 
A token can be a whole word, a subword piece, a single character, or a byte. 
The ID is only a name (a row index into the embedding table), not a quantity. [1, Ch. 2], [4, p. 47]

* **Tokenizer**: 
- input: 
- a fixed map: text → tokens → integer IDs. 
Its vocabulary is learned once from a corpus, e.g. by BPE: start from the 256 bytes and repeatedly add the most frequent adjacent pair as a new token until there are V tokens [2], [3, §2.2]. 
After that, it is deterministic: frequent words become one token, rare words split into pieces.


#### Embedding
- input:     T x V matrix
- output:    T x d matrix    


#### Loss: next-token cross entropy
* the loss of the transformer is the next-token cross entropy 
```python
# Input at position t: 
# token IDs x₁, …, xₜ
# label: yₜ = xₜ₊₁
zₜ = transformer(x₁, …, xₜ)     # model output: V scores
pₜ = softmax(zₜ)                # prediction: V probabilities

# For any token ID c, pₜ[c] is the predicted probability of token c.
L = −(1/T) ∑ₜ₌₁ᵀ ln(pₜ[yₜ])
```

* validation bits per character: 
    - **validation bits**: suppose the next token is xₜ, we look up p(xₜ | previous k chars) in the predicted vector of our model. Then the average of −log₂ p(xₜ | previous k chars) over all xₜ is the validation bits per character. 

* unseen context

* fixed-window model


#### Attention
* Key, Value, Query: 
The QK^T essentially forms s T x T dim bilinear form that represents the token-to-token relation. V is the forward matrix that projects the information to the lower dimension of the transformer. All the weight matrice admit the dimension **d x d_h**. 
    
    - weights matrix:   d x d_h
    - key:      K^T:    d_h x T   
    - value:    Q:      T x d_h
    - query:    V:      T x d_h 

* cost: 
The complexity of the attention mainly contributes to the matrix multiplication:

    - time complexity:  O(T^2) 
    - space complexity: O(T^2)

* other techiques: 
    - **FlashAttention**: the score matrix is not stored in the HBM but compute in-plain in the SRAM:  

        - time complexity:  O(T^2) 
        - space complexity: O(T)

    - **KV Cache**:
    Avoid recomputing the prefix and compute only the q, k, v for the next token. 


* remark: 
    - multi-head
    - BERT  


#### Position
the 







### Appendix
#### Example of the tokenizer 
* **Example: BPE (Byte Pair Encoding)**
```text
INPUT     corpus = every distinct word, split into letters, with its number of occurrences
          K      = number of merges
OUTPUT    merges = the merged pairs, in the order they were learned

REPEAT K times (stop early if no pair is left):

    1. COUNT    count all pairs of neighbouring symbols
                (a word that occurs 9 times counts 9 times)
    2. PICK     take the most frequent pair (a, b)
    3. MERGE    in every word, glue "a b" into one new symbol "ab"
    4. SAVE     add (a, b) to merges


EXAMPLE with K = 3

             the (3x)    then (9x)    this (7x)    most frequent pair
             --------    ---------    ---------    ------------------
start        t h e       t h e n      t h i s      t h      3 + 9 + 7 = 19
merge 1      th e        th e n       th i s       th e     3 + 9     = 12
merge 2      the         the n        th i s       the n    9
merge 3      the         then         th i s

merges     = (t, h), (th, e), (the, n)
new tokens = th, the, then
```
