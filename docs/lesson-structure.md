# Course lesson structure

Use this template for every lesson in the MPC course. Keeping the same order
helps learners know where to find the explanation, example, lab, and practice.

## Standard lesson template

~~~markdown
# Lesson XX — Clear lesson title

> **Big idea:** One sentence explaining the main concept.

## Learning goals

By the end of this lesson, you should be able to:

- ...
- ...
- ...

## 1. The simple idea

### Layer 0 — one-sentence explanation

...

### Layer 1 — intuition or analogy

...

> **Where the analogy breaks:** ...

## 2. Why this matters

Explain the practical problem this concept solves.

## 3. Core concepts

Define important words and symbols using tables.

| Symbol | Meaning | Unit |
| --- | --- | --- |

## 4. Step-by-step mechanics

Break the main process or equation into small steps.

### Step 1: ...

### Step 2: ...

### Step 3: ...

## 5. Visual explanation

Include an SVG, Mermaid diagram, ASCII diagram, or figure.

![Description](../assets/lesson_visual.svg)

*Figure X. Short explanation of the visual.*

## 6. Worked example

Use real numbers and show every important step.

## 7. Common mistakes

> **Common misconception:** Explain the mistake and correct it.

## 8. Python lab

~~~python
# Small runnable example
~~~

Expected output:

~~~text
...
~~~

## 9. Exercises

### Exercise 1

Question.

**Solution:** ...

### Exercise 2

Question.

**Solution:** ...

## 10. Check your understanding

Ask one short question that tests the main idea.

## You can now

Summarize what the learner should be able to do.

## Next lesson

Explain what comes next and why.
~~~

## Consistency rules

Every lesson should use the same heading order and include:

- one clear big idea
- learning goals
- intuition before formal mathematics
- symbol and unit tables
- step-by-step equations
- one visual
- one worked example
- a Python lab when relevant
- exercises with solutions
- a final understanding check
- a “You can now” summary
- a next-lesson explanation

Sections may be omitted only when they genuinely do not apply. The overall
order should remain unchanged.

## Navigation block

Add this near the top or bottom of every lesson:

~~~markdown
[← Previous lesson](00_previous.md) ·
[Course contents](README.md) ·
[Next lesson →](02_next.md)
~~~

Use the real neighboring lesson paths when updating a page. This gives the
course a book-like feel and makes navigation predictable.
