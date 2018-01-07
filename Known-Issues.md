# Input

**`file1.js`**

```js
function add (a, b) {
    return a + b;
}

const sum = add(10 + 20);
```

**`file2.js`**

```js
function add (a, b) {
    return a + b;
}

let sum = add(10 + 20);
```

**`file3.js`**

```js
function add(a, b) {
    return a + b;
}

sum = add (17 + 10);
```

**`file4.js`**

```js
var sum = add (17 + 10);
```

# Output

```json
[
    {
        "seq": [
            "function",
            "add",
            "(",
            "a",
            ",",
            "b",
            ")",
            "{",
            "return",
            "a",
            "+",
            "b",
            ";",
            "}"
        ],
        "total": 14,
        "loc": [
            "./example/test2.js",
            "./example/test1.js",
            "./example/test3.js"
        ],
        "count": 3,
        "score": "6.03"
    },
    {
        "seq": [
            "sum",
            "=",
            "add",
            "(",
            "17",
            "+",
            "10",
            ")",
            ";"
        ],
        "total": 9,
        "loc": [
            "./example/test4.js",
            "./example/test3.js"
        ],
        "count": 2,
        "score": "3.17"
    },
    {
        "seq": [
            "sum",
            "=",
            "add",
            "("
        ],
        "total": 4,
        "loc": [
            "./example/test4.js",
            "./example/test1.js",
            "./example/test2.js"
        ],
        "count": 3,
        "score": "3.17"
    }
]
```

# Doubt

Notice the first entry in the output. It has been correctly identified. The implementation I am using to check whether two sequences have a common string returns the _**longest** shared sequence_. (or sequences if there are more than one sequence with the same length)

But, if you look at the last entry, the count is set to `3`, but it should actually be `4`. The reason it is `3` is that when we compare `file3` and `file4`, we return the **longest** match, and hence the match with smaller length is disregarded.

What do you think?