# Tuesday

**Tuesday is designed around performance, simplicity, and adaptability.**

> Looking for Tuesday in [Swift](https://github.com/AccuostiIndustries/Tuesday-Swift)?

### Installation
Simply open your terminal or command line interface and paste the following.
>pip install git+https://github.com/AccuostiIndustries/Tuesday.git

### Usage
Tuesday can be imported into your project file and initialized in just a few simple lines of code.

```python
import Tuesday

tokenizer = Tuesday.Tuesday()
tokenizer.loadState("your_file.json")
```

Using Tuesday is just as simple. 

```python
inputText = "Tuesday is great!"

encoded = tokenizer.encode(inputText, tokenizer.specials, fast_encode=True) // Returns [84, 11046, 338, 750, 33]
decoded = tokenizer.decode(encoded, tokenizer.specials)

print(decoded) // Prints "Tuesday is great!"
```

### Customization
Tuesday is flexible and allows developers to bring their own vocabularies and use them seamlessly. In order to achieve this, Tuesday accepts the following JSON format.

```json
{"merges": [[32, 97, 256], [58, 95, 257]], "specials": {"50256": "<|endoftext|>", "50257": "<|pad|>"}, "vocab": {"0": [0], "1": [1]}}
```
