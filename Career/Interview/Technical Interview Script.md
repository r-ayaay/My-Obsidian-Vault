
### What I have been up to

Since then, I’ve mainly been focused on finishing my studies. After the internship, the next major requirement for me was my thesis — and I really wanted to finish strong.

My partner and I had to revisit a topic we hadn’t touched in a while, but in just under two months, we were able to refine and finalize our research. We even got to present it at La Salle, where it was nominated for Best Paper, which was a huge achievement for me.

Around that same time, I also took the PhilNITS certification exam — which covers CS fundamentals and software development — and passed it with just about a month of preparation. It really helped reinforce my technical foundation and gave me confidence that I was moving in the right direction.

On top of that, I made it to the Dean’s List in my final semester, and have been spending time reviewing and catching up on tools and tech that align with the job description — especially modern TypeScript, Node.js, and tools like NestJS.

I’ve also improved the way I approach learning and problem-solving — especially using tools like AI and documenting what I learn. I realized that staying adaptable and having a good process is just as important as the knowledge itself.

So while it’s taken me a bit longer than I originally planned to get here, I feel much more prepared now — and I’m genuinely excited at the idea of continuing where we left off, but this time with more experience and maturity to bring to the table.

When it comes to writing code, im not thinking about getting it done quickly but rather i take my time in thorough planning and making sure i fully understand the requirements before i waste my time writing a bunch of code that i might have to correct later

i believe in these occasions, its best to think out loud and explain my decisions throughout the process


### for loops and for each
“I’d use a for loop when I need more control — like breaking early, skipping certain items, or working with await. If I just need to iterate through the array without any of that, forEach() is cleaner and more readable.”


### Proper planning
clarifying the problem & explaining the algorithm and not straight into implementation
I believe that proper planning before jumping into code is crucial — especially for unfamiliar problems. Taking time to understand the requirements and break down the problem helps avoid wasted effort or incorrect assumptions.

Personally, when I’m faced with a technical question I’m not immediately familiar with, I like to **sketch a quick flowchart or diagram**. It helps me visualize the flow of data, identify edge cases early, and decide which tools or structures I might need.

Even just a few minutes of planning often leads to a cleaner and more efficient solution — and makes it easier to explain my thought process clearly to others.


### Correct >> Optimization
“I believe it’s more important to get the logic **correct first** before focusing on optimization. A fast solution that gives the wrong output is still a broken solution.

When approaching a problem, I prioritize writing code that’s **clear, correct, and easy to reason about**. Once I have that working version, I can then look for ways to improve performance or reduce complexity.

This helps avoid premature optimization and keeps the code maintainable — especially when working in a team or under time pressure.


### Searching for answers
 knowing how to find an answer is the most important part of troubleshooting.
 70% of Knowledge is knowing where & how to find the correct answer.

### REST API
API (Application Programming Interface) is a way for two systems or software applications to communicate with each other. 

It’s a set of rules for designing web APIs that allow clients (like browsers or mobile apps) to talk to servers in a standard, predictable way — using HTTP methods.

REST - REpresentational State Transfer
A standardized software architecture style, a specific type of API thats industry known and used.
all about communication, clean & server

Benefits
1. Simple and Standardized
2. Scalable and Stateless
3. high performance because they have caching

REST is a set of rules for building APIs using HTTP methods to perform actions on resources.
It makes communication between frontend and backend simple and consistent. For example, if I want to get a list of users, I send a GET request to /users, and if I want to delete one, I send a DELETE request to /users/:id.

REST api follow the rules of the standard CRUD operations. Create, Read, Update, and Delete, but in the form of HTTP Methods. Which are, Post, Get, Put, and Delete. 


🧠 Why is REST useful?

    It’s easy to understand and works over standard HTTP

    It’s used in almost every modern web or mobile app

    It separates frontend and backend clearly
### React vs Angular
react provides flexibility and freedom while Angular gives stability and reliability (idk why)
client side is user experience driven so thats why there is more preference for react over angular

nestjs its an angular inspired server side framework using typescript for building scalable server-side applications

frontend is driven by user expeirence while back end is data and logic.
on the server, you dont want flexibility but security.

### Agile
Agile is a broad philosophy that promotes flexibility, continuous delivery, and customer feedback. Scrum is a specific framework that implements Agile through structured roles, and sprints
1. Waterfall

    Linear and sequential

    Each phase (requirements → design → coding → testing → deployment) must be completed before moving to the next

    Works best for projects with well-defined, fixed requirements
agile - flexible iterative design and build process

### Get vs Post
“GET is used to retrieve data from a server — it's safe and idempotent, meaning it doesn’t change anything. POST is used to send data to the server to create or trigger something — like submitting a form, uploading data, or creating a new record



### Heaps
A heap is a special kind of binary tree that always maintains a specific order between parent and child nodes.

A heap is a type of binary tree — specifically, it’s a binary heap, which follows special rules on top of being a regular binary tree.

A binary tree is complete if:

All levels are filled from left to right.

The last level may not be full, but must be filled from left (no gaps).

This makes it easy to represent as an array.

“Heaps use a process called heapify. When inserting, I add the value to the end and heapify up — comparing and swapping with the parent until it’s in the correct spot. When removing, I take out the root, replace it with the last element, and heapify down by comparing with its children and swapping with the smaller one. This ensures the heap property stays valid.”

| Operation | Time Complexity |
| --------- | --------------- |
| top()     | O(1)            |
| insert()  | O(logN)         |
| remove()  | O(logN)         |
| heapify() | O(n)            |

### Hash Map / Dictionary
A hash map (or dictionary) is a data structure that stores key-value pairs and allows for fast lookup, insertion, and deletion — usually in O(1) time on average.

🚀 Why are Hash Maps Useful?
Fast lookups: O(1) average case
Great for:
	Counting things (e.g., word frequency)
	Caching results
	Removing duplicates
	Representing associative data (like a Pokémon with its stats)

🔐 Hash Collisions
Sometimes different keys can hash to the same index
Good hash maps use collision resolution techniques like:
	Separate chaining (linked lists at each bucket)
	Open addressing (find the next open slot)

A hash map is a key-value store that allows fast data access, typically in constant time. Internally, it uses a hash function to convert keys into array indices. It’s useful for lookups, counting, caching, and storing relational data. I’ve used it in projects and coding challenges for things like checking duplicates, mapping users to roles, and counting frequencies.

### AI tools
Honestly, it took me longer than expected to finish my degree, and I used to feel a bit behind because of that. But what matters more to me now is that I never gave up — I’m still here, pursuing this career because I’m genuinely passionate about it.

I’ve learned that I may not always have the right answer on the spot, but I’ve proven to myself that I can learn quickly — like how I passed the PhilNITS exam in under a month, and how I adapted fast during my internship at Fullspeed.

One important mindset shift I had was learning to use AI tools like ChatGPT properly. I used to avoid it, thinking it would make me lazy, but during my internship, I saw how professionals used it to enhance their workflow — not replace their thinking.

I realized that, part of being a capable developer today is knowing how to collaborate with AI. It’s not just about prompting — it’s about knowing when the AI gets it wrong, how to debug it, and how to guide it with the right questions.

Because in the end, the result is only as good as the prompt you give — and you can’t give the right prompt if you don’t understand the fundamentals.


### Documenting Learnings
I’ve learned that documenting what I learn is really important — especially in tech, where there’s just so much to absorb. Personally, I like to take notes or make small guides for myself whenever I study a new topic or solve a problem.

I’ve noticed that even if I forget the details later on, I can pick it back up quickly just by referring to my notes. And since I wrote them myself, they’re written in a way that makes sense to me — so it’s easier to reconnect with the concept.


### Staying updated
I stay updated in a few casual but effective ways. I follow relevant tech pages and devs on LinkedIn and Reddit — especially communities around JavaScript, TypeScript, and backend development.

I also scroll through YouTube Shorts pretty often, which surprisingly helps me pick up quick updates. For example, I recently learned that TypeScript switched from their TypeScript compiler to Go, which gave it a 10x performance boost. I also caught a recent VS Code update where they open-sourced GitHub Copilot Chat and added the ability to scroll using the middle mouse button, which was a small change, but something I really appreciated as a daily user.

Overall, I try to stay naturally curious and treat learning like part of my routine — not something I only do when I need it.


### Job desc
Ever since I saw the job description, I’ve been actively reviewing the tech stacks mentioned — particularly modern TypeScript, Node.js, and tools like NestJS, which I assumed might be used given the backend focus.

I wanted to go beyond just knowing the names, so I’ve been trying to understand how everything connects in a real-world migration project, especially one involving converting a PHP application into a backend API.

Even if I don’t know everything yet, I make sure to approach it with curiosity and consistency. I treat the job description not just as a checklist, but as a guide to what I need to learn to contribute effectively.



1. I remember the culture during my internship as supportive and driven. Has the team changed or grown since then?

2. I remember during the Christmas party near the end of my internship, the company announced the resignation of Ms. Aldrichelle Montebon and introduced and welcomed you as the new HR Generalist. Now that I’m back and you’re still with Fullspeed, I wanted to ask — what do you personally enjoy most about working here?

3. Since the role involves communication with the Japanese team, I was wondering — how much collaboration typically happens? And are there any opportunities or support for learning Japanese or better understanding Japanese work culture?

4. lastly, Is there anything in my background that gives you pause or that I could clarify better?

### Research and Strengths
One of the things I really appreciate about being a software engineer is that it’s completely normal — and even expected — to look things up, search online, and refer to documentation while working.

It’s not about memorizing everything, but about knowing how to find the right answers quickly and apply them correctly. That’s part of real-world development — even experienced devs don’t have every method or syntax in their heads all the time.

So I was wondering if it would be alright during the technical portion to do the same — not to rely on it completely, but to simulate how I’d approach a problem in an actual work setting. I think it gives a more realistic view of how I solve problems.


### Big O
time complexity
its used to measure speed and efficiency and how well data structures are actually operating in different scenarios

O(1) - Constant Time
fast an algorithm can operating. it means the operation takes the same amount of time no matter how much data there is 

O(n) - Linear Time
when the operation time increases when the amount of data increase, its proportional to each other

O(log n) logarithmic


Big O	Name	Example
O(1)	Constant time	Accessing an array element arr[
O(log n)	Logarithmic	Binary search
O(n)	Linear time	Looping through an array
O(n log n)	Log-linear	Efficient sorts (merge sort)
O(n²)	Quadratic time	Nested loops
O(2ⁿ)	Exponential time	Recursive brute force (like Fibonacci)
O(n!)	Factorial time	Generating permutations


### Angular 
Angular is a front-end web framework developed and maintained by Google.
It helps developers build dynamic, single-page applications (SPAs) — especially large-scale enterprise apps.


### Typescript
TypeScript adds **static typing** to JavaScript, which helps catch bugs earlier, makes code easier to understand, and improves developer experience — especially in larger codebases or teams.

TypeScript helps me write safer and more maintainable code. It catches common bugs early and gives me confidence when refactoring. In a team setting, it acts like built-in documentation, making it easier to understand how to use functions or data structures — especially in larger projects.

1. Type safety	Detects bugs at compile-time instead of at runtime.
2. Better autocompletion	IDEs like VS Code give smarter suggestions and error checking.
3. Easier refactoring	With explicit types, you can safely rename or refactor code.
4. Clearer documentation	Type annotations explain how functions and objects should be used.
5. Scales better	In large projects or teams, static types reduce miscommunication and misuse of data.


Why do problems go unnoticed in JavaScript until runtime?
Because JavaScript is dynamically typed

You don’t declare types like string, number, or object — the interpreter figures it out while the code is running.

That means errors like undefined properties, wrong data types, or misspelled variable names won't cause any issues until the app is actually executed.

How TypeScript fixes this with static typing
TypeScript is statically typed

It checks types before running the code, during development or compile time.

That means it will warn you early if you try to access something that doesn't exist or use the wrong type.



### MVC
MVC stands for Model, View, and Controller.  it is a software design pattern that separates the 3 concerns to structure user interfaces. and the separation of each concern promotes, reusability and maintainability. The Model handles data and database logic, the View handles what the user sees, and the Controller manages requests and passes data between the Model and View. This separation makes code cleaner and easier to maintain.

### SQL

**Show all tables:**
SHOW TABLES;

**List data from table:**  
SELECT * (or column_1, column_2, …)
FROM _table_name_;

**List data from table (conditional):**
SELECT column_1, column_2
FROM table_name
WHERE
column_name = condition,

**Show columns of a table and display data type:**
SHOW columns FROM table_name
OR
DESCRIBE table_name

**Adding data:**
INSERT INTO table_name
(column_1, column_2,…)
VALUES (value_1, value_2,…);

**Update data:**
UPDATE table_name
SET
column_name = ‘new_value’
WHERE
column_name = condition;

The ALTER TABLE statement is used to add, delete, or modify **columns** in an existing table.
ALTER TABLE _table_name_
ADD _column_name datatype_;

ALTER TABLE _table_name_
DROP COLUMN _column_name_;

ALTER TABLE _table_name_
MODIFY COLUMN _column_name datatype_;
  
*modify is to change data type

Join Syntax
```sql
SELECT table1.column, table2.column
FROM table1
JOIN table2
  ON table1.common_column = table2.common_column;
```