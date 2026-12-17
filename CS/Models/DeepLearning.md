#### Tokenization
* **Token**: 
a unit of text taken from a fixed vocabulary of V entries, each with an integer ID in {0, …, V−1}. 
A token can be a whole word, a subword piece, a single character, or a byte. 
The ID is only a name (a row index into the embedding table), not a quantity. [1, Ch. 2], [4, p. 47]

* **Tokenizer**: 
- input: 
- a fixed map text → tokens → integer IDs. 
Its vocabulary is learned once from a corpus, e.g. by BPE: start from the 256 bytes and repeatedly add the most frequent adjacent pair as a new token until there are V tokens [2], [3, §2.2]. 
After that, it is deterministic: frequent words become one token, rare words split into pieces, and falling back to single bytes means every string can be encoded [3, §2.2].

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

* **NOTE**
    - byte: 8 bits
    - UTF-8: unicode transformation format, used to define the character (symbol, letter, etc.)
    - bigram: 



#### Embedding
* **cross-entropy loss**: 
```python
L = −(1/N) ∑_{n=1}^N log softmax(z_n)_{y_n},   z_n = model(x_n)
softmax(z)_c = e^{z_c} / ∑_j e^{z_j}
# z_n: logits of example n, 
# y_n: true class of example n
```

* **validation bits per character**: 
    - validation bits: suppose the next token is x_t, we look up p(x_t | previous k chars) in the predicted vector of our model. 
    - Then the average of −log₂ p(x_t | previous k chars) is the validation bits per character. 

*1 a context length



- unseen context

* fixed-window model


#### Attention
* 