# Python Programming Assignment: Data Processing and Analysis

This directory contains the solutions for the "Python Programming Assignment" focused on data analysis, validation, and processing using standard Python data structures (dictionaries, lists, strings, and tuples).

The primary code is available in the provided Jupyter Notebook: `Assignment_3.ipynb`. 

Below is a detailed explanation of the logic and Python concepts used in each problem statement.

---

## Code Explanations

### Problem 1: Employee Performance Bonus Eligibility
**Goal**: Find employees with the highest score in a dictionary and handle ties.
**How the code works**:
1. **Find Highest Score**: We use the `max()` built-in function on `employees.values()` to pinpoint the maximum performance score out of all entries.
2. **Find Top Performers**: A list comprehension is used to iterate over all `(name, score)` pairs using `employees.items()`. It checks if a given `score` matches the `highest_score`. If it does, the employee's name is added to the `top_performers` list.
3. **Display**: The `join()` method cleanly concatenates the list of names with commas for the final output string.

### Problem 2: Search Query Keyword Analysis
**Goal**: Count word frequencies in a string while ignoring case and punctuation, and print words that appear more than once.
**How the code works**:
1. **Clean Input**: 
   - `query.lower()` makes all characters lowercase so "Buy" and "buy" are treated as the same word.
   - `translate(...)` in combination with `string.punctuation` removes common punctuation marks from the string.
2. **Tokenization**: `split()` breaks the cleaned sentence into a Python list of individual words.
3. **Count Frequencies**: We initialize an empty dictionary `word_counts`. We loop through the words, incrementing the count for each. `dict.get(word, 0)` is used to return `0` if the word isn't in the dictionary yet, preventing key errors.
4. **Filter Results**: A dictionary comprehension is used to create a new dictionary containing only the keywords where the final count is `> 1`.

### Problem 3: Sensor Data Validation
**Goal**: Filter a list for even numbers and store them as `(index, value)` tuple pairs.
**How the code works**:
1. **Enumerate List**: The `enumerate()` function is very useful here. It loops over the sensor readings and provides both the current index (the `hour`) and the item (the `reading`).
2. **Check for Even Numbers**: The modulo operator (`% 2 == 0`) determines if the reading is evenly divisible by 2 (meaning it is an even/valid reading).
3. **Create Tuples**: If valid, we append a tuple `(hour, reading)` to our `valid_readings` list.

### Problem 4: Email Domain Usage Analysis
**Goal**: Determine the percentage breakdown of different email domains in a list of email addresses.
**How the code works**:
1. **Extract Domains**: We loop through the `emails` list. For each email, we use `split('@')` which divides the string into two parts: the username and the domain. Position `[1]` grabs the domain.
2. **Count Domains**: Just like in Problem 2, we use a dictionary to keep a running tally of each distinct domain.
3. **Calculate Percentages**: We iterate through the tallied domain dictionary. We divide each domain's count by the total number of emails (`len(emails)`), multiply by 100, and format the output.

### Problem 5: Sales Spike Detection
**Goal**: Detect values in a list that are more than 30% above the list's overall average.
**How the code works**:
1. **Calculate Average**: `sum(sales) / len(sales)` yields the mean day-to-day sales value in the list.
2. **Calculate Threshold**: Multiplying the average by `1.30` calculates the exact numerical threshold representing a 30% spike above the average.
3. **Detect Spikes**: We loop through the sales data using `enumerate(sales, start=1)`—using `start=1` because the problem asks for "Day 1", "Day 2", etc., rather than starting at index 0. If the day's sale exceeds the calculated threshold, it is printed.

### Problem 6: Duplicate User ID Detection
**Goal**: Find items in a list that appear multiple times and print how many times they appear.
**How the code works**:
1. **Count Frequencies**: We create an empty `id_counts` dictionary. We loop through the `user_ids` list and tally up the occurrences of every single user ID using the `.get(uid, 0) + 1` method.
2. **Display Duplicates**: Finally, we loop through the dictionary of counts. We use an `if` statement to check if the count is strictly greater than `1` (which means it's a duplicate) and print it.
