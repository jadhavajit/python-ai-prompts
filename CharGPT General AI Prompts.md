# python-ai-prompts

Here are **general AI prompts every Python developer should know** 🐍🤖.
These are **not tied to any specific framework**, so they work for **backend APIs, scripts, automation, data processing, debugging, and system design**.

---

# 1️⃣ Explain Code Clearly

Use when reading **legacy code or complex logic**.

**Prompt**

```
Explain the following Python code step by step.

Focus on:
- what the code does
- logic flow
- edge cases
- potential bugs

Code:
<PASTE CODE>
```

---

# 2️⃣ Debug an Error

Useful when you get **stack traces or runtime errors**.

**Prompt**

```
Analyze this Python error and explain the root cause.

Provide:
- explanation
- fix
- improved code

Error:
<STACK TRACE>

Code:
<PASTE CODE>
```

---

# 3️⃣ Improve Code Quality

Great for **clean code and best practices**.

**Prompt**

```
Refactor this Python code to follow best practices.

Focus on:
- readability
- modular design
- Pythonic style
- performance improvements

Code:
<PASTE CODE>
```

---

# 4️⃣ Optimize Performance

Helpful when **scripts or APIs are slow**.

**Prompt**

```
Optimize the following Python code for better performance.

Consider:
- time complexity
- memory usage
- better data structures
- vectorization or async if needed

Code:
<PASTE CODE>
```

---

# 5️⃣ Generate Unit Tests

Useful for **pytest or unittest**.

**Prompt**

```
Write unit tests for the following Python function using pytest.

Include:
- normal cases
- edge cases
- invalid inputs

Code:
<PASTE CODE>
```

---

# 6️⃣ Convert Code Style

Useful when migrating projects.

**Prompt**

```
Convert this Python code into a more Pythonic implementation.

Use:
- list/dict comprehensions
- context managers
- standard library improvements
```

---

# 7️⃣ Convert Between Frameworks

Very helpful for **modernizing codebases**.

**Prompt**

```
Convert this Python code from Flask to FastAPI.

Ensure:
- async support
- request validation
- proper response models
```

---

# 8️⃣ Generate Documentation

Useful when writing **docstrings or API docs**.

**Prompt**

```
Generate clear documentation and docstrings for the following Python module.

Include:
- function descriptions
- parameters
- return values
- usage examples
```

---

# 9️⃣ Design a Python Project Structure

Helpful when starting new projects.

**Prompt**

```
Suggest a clean project structure for a Python backend service.

Include:
- modular architecture
- testing structure
- configuration management
- logging
```

---

# 🔟 Code Review Prompt

Useful during **PR reviews or self review**.

**Prompt**

```
Act as a senior Python engineer and review the following code.

Identify:
- bugs
- security risks
- performance issues
- maintainability problems
```

---

# 3 Power Prompts (Advanced Developers Use These)

### Architecture Prompt

```
Design a scalable architecture for this Python service.

Requirements:
<describe system>

Include:
- database
- caching
- scaling
- monitoring
```

---

### Security Prompt

```
Analyze this Python code for security vulnerabilities.

Focus on:
- injection risks
- authentication flaws
- insecure dependencies
```

---

### Production Hardening Prompt

```
Convert this prototype Python code into production-ready code.

Add:
- logging
- retries
- error handling
- configuration management
```

---

# Simple Prompt Formula (Very Powerful)

A good AI prompt follows this structure:

```
Role + Task + Constraints + Input
```

Example:

```
Act as a senior Python backend engineer.

Optimize the following code for performance and readability.

Constraints:
- Python 3.11
- Production ready

Code:
<PASTE CODE>
```

---

