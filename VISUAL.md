# What happens when you hit Enter on ChatGPT

A step by step picture, with no math. The example message is:

> Why do cats knock things over?

## The whole trip in one diagram

```mermaid
flowchart TD
    A[You hit Enter] --> B[Your text travels to a data center]
    B --> C[Text is chopped into tokens]
    C --> D[Each token becomes a list of numbers]
    D --> E[GPUs run the model over those numbers]
    E --> F[Model scores every possible next token]
    F --> G[One token is picked]
    G --> H[Token is sent to your screen]
    H --> I{Done?}
    I -- no --> E
    I -- yes --> J[Answer finished]
```

If the diagram does not show, here is the same thing in text:

```
You -> internet -> data center -> tokens -> numbers -> GPUs -> next token
                                                         ^         |
                                                         |_________|   repeat until done
```

## 1. Your message leaves your device

Your browser or app sends the text over an encrypted connection to OpenAI's servers. Your phone or laptop does none of the thinking. It is a screen and a keyboard for a computer far away.

The message does not go alone. The earlier messages in the chat and some hidden instructions from OpenAI are sent to the model along with it. The model has no memory between requests, so the whole conversation is replayed every time.

## 2. Text becomes tokens

The model cannot read letters. A program called a tokenizer chops text into pieces called tokens and swaps each piece for an ID number.

With `o200k_base`, the tokenizer OpenAI published for its GPT-4o models, our sentence is 7 tokens:

```
 "Why"   " do"   " cats"   " knock"   " things"   " over"   "?"
   |       |        |          |           |          |       |
 13903    621     28854      27082        3283       1072     30
```

Things to notice:

- The space belongs to the word after it. `" cats"` with a space is a different token from `"cats"`.
- Common words are one token. Rare or long words get split into several.
- A rough rule for English: 1 token is about three quarters of a word.

You can check these numbers yourself with OpenAI's `tiktoken` library:

```python
import tiktoken
enc = tiktoken.get_encoding("o200k_base")
print(enc.encode("Why do cats knock things over?"))
# [13903, 621, 28854, 27082, 3283, 1072, 30]
```

Newer models may use a different tokenizer, so the IDs can differ. The idea is the same.

## 3. Tokens become embeddings

An ID like 28854 is only a label. The model looks each ID up in a giant table and pulls out a long list of numbers called an embedding. Think of it as coordinates on a map with thousands of directions instead of two.

```
28854 (" cats")  ->  [ 0.12, -0.87, 0.33, 0.05, ... thousands more ]
```

Tokens with related meanings end up near each other on that map. " cats" sits closer to " dogs" than to " invoice". Nobody typed those positions in. They were learned during training.

The model also adds information about the order of the tokens, so "cats knock things" is not the same as "things knock cats".

## 4. GPUs do the math

Those lists of numbers go into the model, which runs on GPUs in a data center. A GPU is a chip that can do a huge number of simple multiplications at the same time, which is exactly what this job is.

Inside the model the numbers pass through many layers. In each layer every token looks at the other tokens and updates itself based on which ones matter to it. This is called attention. It is how the model works out that "knock" is something the "cats" are doing, and that "over" belongs with "knock".

```
 Why   do   cats   knock   things   over   ?
  \     \     \      |       /       /    /
   \_____\_____\_____|______/_______/____/
              every token looks at
              every token before it
                     |
              layer 1, layer 2, ... many layers
```

## 5. The model predicts ONE next token

After the last layer, the model gives a score to every token in its vocabulary (about 200,000 of them for this tokenizer). The scores become probabilities. The numbers below are invented to show the shape of it:

```
next token      chance
" Cats"          41%
" It"            17%
" There"          9%
" Because"        6%
... roughly 200,000 other options sharing the rest
```

Then one is picked. It is usually a likely one but not always the top one. That bit of randomness is why you can ask the same question twice and get different wording.

This is the key idea. The model never writes a whole answer in one go. It only ever answers the question "what comes next?"

## 6. The loop

The picked token is added to the end of the text, and the whole thing runs again to get the next one.

```
Why do cats knock things over?                    ->  " Cats"
Why do cats knock things over? Cats               ->  " knock"
Why do cats knock things over? Cats knock         ->  " things"
Why do cats knock things over? Cats knock things  ->  " over"
...
```

It keeps going until the model picks a special "I am done" token, or hits a length limit. A 300 word answer is roughly 400 trips around this loop.

## 7. Streaming

Each token is sent to your screen as soon as it is picked. That is why the answer appears a few words at a time. It is not a typing animation. You are watching the loop run live.

## 8. When does it search the web?

The model only knows what was in its training data, which stops at a cutoff date. For anything newer, or anything it should look up, it can use a search tool.

```
You ask something recent
        |
The model writes a search request instead of an answer
        |
A separate system runs the search and fetches pages
        |
The text of those pages is pasted into the conversation as more tokens
        |
The same next-token loop runs again, now with the pages in view
```

So search does not change how the model works. It only changes what text is in front of it. Search usually kicks in when you ask about news, prices, scores, or anything with "today" or "latest" in it, or when you turn search on yourself. For "why do cats knock things over?" it usually answers from what it already learned.

## Honest notes

- This is the general design of large language models like the ones behind ChatGPT. OpenAI does not publish every detail of its production system, such as exact embedding sizes or how many layers each model has.
- The token IDs are real and were checked with the `o200k_base` tokenizer. The probabilities in step 5 are made up for illustration.
- "Thinking" models do extra hidden rounds of the same loop before they show you an answer. It is the same machine, running longer.
