# 🕵️ Party Invite Auto‑Reply — GCSE Computer Science Activity

## Scenario
Imagine we emailed some invitations to a party and these friends reply.  
We’re going to make a **simple auto‑reply app** that sends messages back to each person.

```python
invites = ["Pierre", "Pippa", "Jon", "Chris", "Abdul"]
```

---

## 🕵️ Detective Rule
Any time you’re using **data**, put your **detective hat on** 🧢  
That means: **print your results to check what’s going on**.

---

## Step 1: Test the list

```python
print(invites)
```

### MWB (Mini Whiteboard)
**What will be printed to the screen?**

---

## Step 2: We need a loop

We want to reply to **every invite**, so we need to **iterate** over the list.

Starter code:

```python
for i in range(?):
    ??????
```

Think back… when did you last use a `for` loop?  
**Think: Spirograph** 🌀

---

## Step 3: How many times should the loop run?

The loop needs to repeat **n times**, where:

> **n = number of items in the list**

### MWB
**How many items are in the `invites` list?**

---

## Step 4: Testing a `for` loop (detective mode)

```python
for i in range(4):
    print(i)
```

### MWB
**What will be printed?**

---

## Step 5: What does `i` do? (Scope)

Key idea:

> In `for i in range()`, `i` is a **loop variable** whose **scope is the for loop**.  
> It **stores the current value** from the range while the loop is running.

Use these words in your explanation:
**list, scope, loop variable, stores, data, iteration, index**

---

## Step 6: Using `i` with a list

Print **Pippa** to the console:

```python
invites[1]
```

### MWB
**Why does this print Pippa?**

---

### Square brackets explained
- Square brackets are used to **access data in a list**
- The number inside is an **index**
- Indexes start at **0**

---

## Step 7: Complete the loop

Complete the loop so that **all invites are printed**.

### MWB
```python
for i in range(?):
    print(invites[?])
```

Correct version:

```python
for i in range(len(invites)):
    print(invites[i])
```

---

## Step 8: Adding selection (decision making)

🚨 **Problem**
Pippa and Jon **can’t be at the same party**.

We now need to use **selection** (`if`) to make a decision.

### MWB
**What expression could we use to check a name?**

Examples:
```python
invites[i] == "Pippa"
invites[i] == "Jon"
```

---

## Step 9: Final Auto‑Reply Program

```python
invites = ["Pierre", "Pippa", "Jon", "Chris", "Abdul"]

for i in range(len(invites)):

    if invites[i] == "Pippa":
        print("Hi Pippa, sorry – Jon is coming to the party so you can’t attend.")

    elif invites[i] == "Jon":
        print("Hi Jon, you’re invited to the party at 12 Code Street.")

    else:
        print("Hi " + invites[i] + ", you’re invited to the party at 12 Code Street.")
```

---

## GCSE Exam Reflection
Students should be able to explain that:
- A **for loop** is used to iterate through a list
- `i` is a **loop variable** whose **scope is the loop**
- **Selection** is used to make decisions based on data
- **Indexes** are used to access list items

---

## Extension (Optional)
- Replace `len(invites)` with a number and see what breaks
- Add a new rule for another name
- Change the reply message to include a different address
