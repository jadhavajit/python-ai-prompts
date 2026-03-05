For **GitHub Copilot**, prompts are usually written as **comments inside the code**.
The clearer the comment, the better Copilot generates the code. Think of it like **giving instructions to a junior developer** 💡.

Below are **general Copilot prompts (comment-style) that every Python developer should know**.

---

# 1️⃣ Generate a Function

Use when starting a new feature.

```python
# function to check if a string is palindrome
# ignore spaces and case
# return True or False
```

Copilot will generate the implementation.

---

# 2️⃣ Data Processing

Very useful for scripts and automation.

```python
# read a CSV file and return rows where age > 30
# handle missing values
# return result as list of dictionaries
```

---

# 3️⃣ API Endpoint

Good for backend development.

```python
# FastAPI endpoint to fetch user by id
# return 404 if user not found
# response should include id, name, email
```

---

# 4️⃣ Database Query

For SQL/ORM tasks.

```python
# SQLAlchemy query to get active users
# order by created_at descending
# limit to 50 records
```

---

# 5️⃣ Error Handling

Helps create safer code.

```python
# function to fetch data from an API
# retry 3 times if request fails
# raise custom exception if all retries fail
```

---

# 6️⃣ Write Unit Tests

Works very well with Copilot.

```python
# pytest tests for the following function
# include edge cases and invalid inputs
```

---

# 7️⃣ Refactor Code

Place this above messy code.

```python
# refactor this function to make it more Pythonic
# improve readability and performance
```

---

# 8️⃣ Add Logging

Useful for production code.

```python
# add proper logging to this function
# log errors and important steps
```

---

# 9️⃣ File Processing

Common automation task.

```python
# read all JSON files from a directory
# combine them into a single list
# remove duplicate entries
```

---

# 🔟 Algorithm Implementation

Helpful during interviews.

```python
# function to find longest substring without repeating characters
# use efficient sliding window approach
```

---

# Tips for Writing Good Copilot Prompts

### 1️⃣ Be very specific

Bad prompt:

```python
# process data
```

Better:

```python
# process list of orders and calculate total revenue per customer
```

---

### 2️⃣ Mention inputs and outputs

Example:

```python
# function that takes list of integers
# return list of unique numbers sorted ascending
```

---

### 3️⃣ Mention libraries

Example:

```python
# use pandas to group sales data by region and calculate total revenue
```

---

# Powerful Copilot Prompt Template

Use this structure:

```python
# create a function that:
# - input: <input>
# - output: <output>
# - requirements:
#   - <rule1>
#   - <rule2>
```

Example:

```python
# create a function that:
# input: list of integers
# output: list of top 3 largest numbers
# requirements:
# - handle duplicates
# - return sorted result
```

---

# Example: Copilot Generating Full Feature

```python
# FastAPI endpoint to upload a CSV file
# parse the file using pandas
# store records in PostgreSQL
# return number of rows inserted
```

Copilot can generate **80–90% of the code** from this.

---
