# inj0.1

test for vuln:
filter?category=Gifts'
filter?category=Gifts'--
[what happens?: Select * from filter Where category = 'Gifts' --/; ]
**or**
filter?category=' OR 1=1 --

### 2. The Logic (The "OR" Magic)

The keyword `OR`is the dangerous part. In logic, if you use `OR`, **only one side needs to be true** for the whole thing to be valid.

The database looks at every single row in the table and asks two questions:

1. **Question A:** Is the category empty? -> **FALSE** (Most rows have a category).

2. **Question B:** Does 1 equal 1? -> **TRUE** (This is a universal fact).

Since **Question B** is always True, the database concludes: **"This row matches!"**

### 3. The "Doorman" Analogy

Imagine a bouncer at a club has a strict list:

- **Rule:** "Only let people in if their name is 'Bob'."

You walk up and change the rule on his clipboard to:

- **New Rule:** "Only let people in if their name is 'Bob' **OR** if they are breathing."

Suddenly, the bouncer looks at everyone in line:

- "Are you Bob? No. Are you breathing? Yes. **Come in.** "

- "Are you Bob? No. Are you breathing? Yes. **Come in.** "

By adding a condition that is **always true** ( `1=1`), you effectively removed the filter entirely.

### 4. Why the `--`is crucial here

If you didn't add the `--`at the end, the query would look like this:

SQL

```text
... WHERE category = '' OR 1=1 '
```

That trailing quote `'`(the developer's closing bookend) would cause a syntax error, and you'd likely get an error message instead of the data. The `--`ensures the database ignores that last bit of broken code.

**Login:**
[what happens: Select * from users Where username='administrator' And password='admin123';]
*what we could do?*
username : administrator' OR 1=1 --

### 3. Why the `--`Fixes It

This is why you add the comment ( `--` or `#`). You are telling the database: "I closed the string myself, so please **ignore the developer's dangling quote at the end** ."

- **Your Input:** `administrator' --`

**Final Execution:**

SQL

```SQL
SELECT * FROM users WHERE username = 'administrator' --'
```

The database reads up to the `--`and stops. The developer's final quote is commented out (ignored).

---

### "Which is in most sites?"

**Single Quotes ( `'`) are the absolute standard.**

- **95% of the time:** String inputs (names, emails, passwords) are wrapped in single quotes: `WHERE user = 'input'`.

- **Numbers:** Often have **NO quotes** at all: `WHERE id = 10`. (This is why you don't always need a quote to hack ID numbers).

- **Double Quotes ( `"`):** Rarely used in SQL for values, but sometimes seen in specific databases (like ancient Access DBs or specific configurations).

**Summary:** You are almost always fighting against a developer who wrote `username = '...'`. Your goal is to escape that "cage" by providing your own `'`.
