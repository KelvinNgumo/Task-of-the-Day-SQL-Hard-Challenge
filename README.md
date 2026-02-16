# Task of the Day – SQL Hard Challenge 

Write an SQL query that:
* For each customer, calculate their **LONGEST** streak of **CONSECUTIVE** months where total monthly spending ≥ 1000.
* Rank customers by:
    1.  Longest streak (**DESC**)
    2.  If tied, by lifetime spending (**DESC**)
* Return **ONLY** the **TOP 3** customers.

**Output Columns:**
`customer_id`, `name`, `longest_streak`, `lifetime_spending`, `rank`

**Challenge Test ** 🔥
Testing how i have understood window functions and streak logic 😎💻

---

# Code Explanation

This query uses a modular approach called **CTEs (Common Table Expressions)**. Think of each section starting with `WITH` as a temporary table we build step-by-step to get to the final answer.



### 1. MonthlyAgg: The Preparation
In the raw orders table, one customer might have 5 orders in one month. We can't calculate a streak yet because we need to know the total for that month.
* **What it does:** It squashes all orders from the same month into a single row.
* **Key Function:** `strftime('%Y-%m', ...)` turns a date like `2024-01-15` into `2024-01` so we can group by it.

### 2. StreakGroups: The "Magic" Logic (Gaps & Islands)
This is the hardest part to grasp. We need to identify which months are consecutive.
* **The Math:** We calculate a "Month Index" $(Year \times 12 + Month)$ and subtract the `ROW_NUMBER()` from it.
* **Why?**
    * If months are consecutive (e.g., Month 10, 11, 12) and row numbers are (1, 2, 3), the result of the subtraction is always the same ($10-1=9, 11-2=9, 12-3=9$).
    * If there is a gap (e.g., Month 10, 12), the subtraction result changes ($10-1=9, 12-2=10$).
* **Result:** All consecutive months get the same `group_id`.

### 3. MaxStreaks: Counting the Groups
Now that we have `group_ids`, we simply count how many rows are in each group.
* **Example:** If Carol has three months with `group_id` 9, then her streak is 3.

### 4. FinalStats: Bringing it all Together
We have the streaks, but we don't have the customers' names or their lifetime total spend yet.
* **The Join:** We connect our streak data back to the customers and orders tables.
* **The Aggregation:** We use `MAX(streak_len)` because a customer might have multiple streaks (e.g., a 2-month streak in January and a 4-month streak in June). We only want the longest one.

### 5. The Final SELECT: The Leaderboard
This is where we prepare the "Top 3" for the KeDataLab challenge.
* **RANK() OVER(...):** This creates the 1, 2, 3 ranking.
* **Tie-breaking:** The `ORDER BY longest_streak DESC, lifetime_spending DESC` ensures that if two people have a 2-month streak, the one who spent more money overall gets the higher rank.
* **LIMIT 3:** We only want the winners!

---

### Summary of the Flow
1.  **Summarize** (Monthly totals)
2.  **Identify** (Find consecutive groups)
3.  **Measure** (Count streak lengths)
4.  **Combine** (Add names and lifetime totals)
5.  **Rank** (Sort and pick the Top 3)