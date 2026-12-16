
**(Hajimemashite)** – “Nice to meet you.”

**(Kyō wa osewa ni narimashita)** – “Thank you for your time today.”

(Mada benkyō shite imasu node, sukoshi dake wakarimasu.)
➡️ “Since I’m still studying, I can only speak a little.”

(Sukoshi dake wakarimasu.)
➡️ “I understand just a little.”


# Common HR Questions (Personal Fit, Motivation)

## Tell me about yourself.
Hello again, you can call me Antony. I’m a recent Computer Science graduate from the University of San Carlos, which is recognized as one of the top schools here in the Philippines.

I have close to a year of internship experience across two companies. My first was as a Full-stack Web Developer, where I was working independently making responsive web pages.

After that, I interned at Fullspeed Technologies under Sir Ardie’s guidance for 6 months. I worked with Laravel and Livewire, and also took on some informal leadership responsibilities by helping my co-interns meet deadlines.

After my internships, I completed my academics and I built projects using Next.js, and even integrated an R backend with Docker, which strengthened both my frontend and backend skills.

I also passed the PhilNITS Fundamental IT exam, which follows the Japanese national IT standards for software engineers.

Finally, in my last year of university, I also worked as a peer instructor, tutoring junior students — which helped me improve my communication and mentoring skills.

I enjoy solving problems, learning quickly, and working in environments with experienced developers. That’s why I’m very excited about the opportunity to return to Fullspeed and continue growing here.”

## Why do you want to work at Fullspeed again?
Because Ive genuinely enjoyed my time at fullspeed. Additionally, Ive done further research into fullspeed by checking glassdoor. The reviews talked about excellent management and worklife balance. During my short term in fullspeed, I can say the I shared the same sentiments. Ive also checked in linkedin and what caught my attention was how the employees have a lot of experiences before joining fullspeed and to me that shows the fullspeed is filled with capable people which could breed an excellent environment for developing strong technical and professionals skills. I also couldn't forget being under the mentorship of Sir Raymond, who helped guided our team and foster good habits and discipline. Coming back to Fullspeed feels like a natural next step. I already know the workflow and culture, and  I’m confident I can contribute more meaningfully and grow alongside the team. 

Also, I saw that this role involves frequent communication with the Japanese team. That really interested me — I’ve always wanted to work in a cross-cultural environment, and I’d love to develop my communication skills in that kind of setting.

I’m even considering studying Japanese and aiming for a JLPT N3 certification in the future, especially if it helps me collaborate better with the team and grow in the company.


## What did you like most and least about your internship at Fullspeed?
What I liked most was the autonomy. I was given real tasks and trusted to handle them with minimal supervision, and that motivated me to deliver quality work.

What I liked least was something I take accountability for—I regret not interacting more with the other employees. My team and I bonded well, but we still felt somewhat isolated. Looking back, I wish I had stepped out of my comfort zone more to connect with the broader team.

## How did your internship at Fullspeed prepare you for this role?
It gave me a solid introduction to how a real-world software team operates—especially with Laravel, Git, and deployment workflows. I also became familiar with Fullspeed’s internal culture, communication style, and expectations. That familiarity makes me confident I can adapt quickly and start contributing from day one.

## Challenge or Mistakes
If I make a mistake, my approach is to acknowledge it quickly, figure out the root cause, and correct it. I also try to document or share what I learned so it doesn’t repeat. For challenges I’m unsure about, I start by researching and testing possible solutions, and if I still can’t resolve it, I consult teammates or seniors. That way, progress continues and we avoid bottlenecks.

## Where do you see yourself in 3–5 years?
I see myself growing into a role with higher responsibilities—still hands-on with development, but also mentoring junior developers and contributing to decisions on system design and architecture. What’s most important to me is being part of a team where I’m continuously learning and contributing to meaningful projects. I’d like to achieve that growth here at Fullspeed.

## Why should we hire you?
I was hoping you’d ask that.

I understand you're looking for someone with strong analytical and problem-solving skills, a solid grasp of data structures and design patterns, and someone capable of analyzing an existing PHP codebase, building APIs, and handling database refactoring. I believe I can deliver on those expectations, and here’s why:

First, my prior internship at Fullspeed gives me a clear edge. I’m already familiar with the company’s workflow, culture, and expectations — which means I can integrate quickly and begin contributing without a long adjustment period.

Since my internship, I’ve continued to grow both academically and technically. I completed my thesis under tight deadlines, revisited and refined our work, and presented it at a national conference where it was nominated for Best Paper.

I also passed the PhilNITS certification, which tested my knowledge of computer science fundamentals, programming, and software development — all with just a month of preparation

The certification is based on Japan’s national IT skill standard created by the Information-Technology Promotion Agency of Japan which is used to certify IT professionals

These experiences show that I’m a fast, motivated learner who can perform under pressure and work well independently or with a team.


## Leadership
Yes, during my internship, there were times when I informally guided teammates to stay aligned with deadlines and task priorities. I’m not claiming to be an expert leader yet, but I naturally step in to organize when needed. I’d like to develop that further over time, ideally by learning from managers and seniors here.

## questions for HR
1. How do you see this role growing in the next 2–3 years?
2. What do you see as the company’s biggest priorities or goals in the next few years?
3. Will there be opportunities in the future to collaborate with the Japanese team, either through projects or training? I would really like to improve both my technical skills and my professional Japanese language ability.
4. What qualities do you value most in employees who grow and succeed at Fullspeed?
5. What role do you see younger developers like myself playing in Fullspeed’s future growth?

6. Are there opportunities for mentorship or training for new developers in the department?
7. What do you enjoy most about leading your team here at Fullspeed?






## Character and Effective Communication
I believe effective communication is essential when solving problems.

First, it helps everyone involved clearly understand the issue — whether it’s a technical bug or a misunderstanding in requirements. Without clear communication, we risk solving the wrong problem.

Second, being able to explain things in simple, layman’s terms ensures that even non-technical team members or stakeholders can follow along and contribute meaningfully.

Third, respectful communication builds trust. When everyone feels heard, they’re more open to collaborating and sharing ideas.

Lastly, I’ve found that great solutions often come from people with different experiences and perspectives. Good communication helps surface those insights, which you might miss if you're working alone or not listening actively.



# Technical Questions


## Can you walk us through a project you deployed using SSH and SFTP?

Sure. During my internship at Fullspeed, I worked on a Laravel-based project that needed to be deployed to a staging server.

I connected to the server via SSH, navigated to the appropriate directory, and used SFTP to upload the project files. At first, I was uploading the entire project folder each time, which was inefficient. After getting feedback, I learned to only update the files that changed, which made the process faster and avoided disrupting configurations or cached files on the server.

## What challenges did you face while deploying to staging/production environments?

The biggest challenge early on was managing updates. Initially, I would copy the whole project over again, which wasn’t ideal and risked overwriting settings or causing downtime.

I later learned to do more controlled updates by uploading only modified files and double-checking permissions and .env configurations to ensure everything ran smoothly after deployment.

## How do you validate form input in Laravel (server-side and/or with Livewire)?

Laravel uses built-in validation methods like $request->validate() on the server side. For Livewire, validation can be done reactively using the validate() or validateOnly() methods inside the component class.

CSRF protection is also enabled by default in Laravel through middleware, so tokens are automatically verified for every POST request.

## Have you worked with Laravel migrations and seeders? What’s the difference?

Yes. Migrations define the structure of your database — like tables and columns — using PHP. It’s a version control system for your database schema.

Seeders, on the other hand, populate your tables with test or default data. For example, you can create a UsersTableSeeder to insert fake users for testing purposes. They’re useful for quickly setting up environments during development.

## What’s the difference between React and Next.js?

    React is a library for building user interfaces. It handles the frontend only and focuses on components, state, and rendering.

    Next.js is a framework built on top of React. It adds features like server-side rendering (SSR), routing, and API routes — things you’d need to set up manually in React. It makes full-stack development easier with built-in tools.

## Explain how state management works in React.

React uses state to track dynamic data in components. For example, you can declare const [count, setCount] = useState(0) to manage a counter.

When the state changes, React automatically re-renders the component to reflect the new value. For larger applications, state can be lifted up, passed via props, or managed using libraries like Redux or Context API.

## What are React hooks, and which ones have you used the most?

Hooks are functions that let you use state and lifecycle features in functional components.

I’ve used useState for tracking values, useEffect for side effects like fetching data or syncing with localStorage, and useRef for referencing DOM elements. They make functional components just as powerful as class components, but more concise.

## What is SSR (server-side rendering), and why would you use it in a Next.js app?

SSR means rendering the HTML of a page on the server before sending it to the client. In Next.js, this is done using functions like getServerSideProps().

It’s useful for SEO, since search engines can index fully rendered pages, and it helps with faster first-page load for users on slow devices or networks.

## How did you connect your R backend to your Next.js frontend in your Cubic Splines Calculator project?

Locally, I ran the R backend as a script using an HTTP server package from CRAN (like plumber). I then sent requests from the Next.js frontend using fetch or axios, treating the R script as a local API. It let me offload the math-heavy logic to R while keeping the frontend reactive and clean.

## Why did you use Docker for that project? What was inside your Dockerfile?

We used Docker to ensure the R environment and dependencies were consistent, especially for our professor who had to review and run our code.

The Dockerfile included the base R image, installed the necessary CRAN packages like plumber, and copied over the script files. It exposed the R API via a specified port, so we could easily spin it up and access it from the frontend without dealing with system compatibility issues.

## What is the difference between SQL and NoSQL? When would you use each?

SQL databases like MySQL or PostgreSQL are relational — they use structured tables and schemas. They’re great for complex queries and relationships, like in financial systems or inventory.

NoSQL databases like MongoDB are schema-less and store data as JSON-like documents. They’re ideal for flexible or unstructured data, like user-generated content or real-time analytics.

I’ve mainly worked with SQL, but I also used MongoDB during my internship with Hatchit Solutions.

## What is REST, and can you describe the basic structure of a REST API?

REST stands for Representational State Transfer. It’s a set of principles for designing APIs. A RESTful API uses standard HTTP methods like GET, POST, PUT, DELETE.

Each endpoint represents a resource — for example, /users for a list of users, or /users/:id for a specific one.

The client makes a request, and the server responds with data, usually in JSON format. It’s stateless, so each request contains all the info needed.

## Difference between Nest and Next

Next.js is a frontend framework built on React. It's used for building dynamic web apps and supports server-side rendering for SEO. NestJS, on the other hand, is a backend framework built with Node.js and TypeScript. It's used for building structured, scalable APIs or services. I’d use Next.js to build the UI and NestJS to power the backend APIs.

## What is Node.js
Node.js is a runtime that lets you run JavaScript on the server side. It’s event-driven and non-blocking, which makes it great for building fast and scalable APIs or real-time applications and that the npm ecosystem makes development faster with so many reusable modules



## What is a cubic spline
A **cubic spline** is a smooth curve made by **stitching together small cubic polynomials** between a set of known points (called **knots**).

It’s like **drawing a smooth curve** through a bunch of dots, but instead of one big curve, it uses several **smaller curve segments** that connect seamlessly.

For my Cubic Splines Calculator project, I built a full-stack setup using Next.js for the frontend and R for the backend, since the spline logic was written in R.

I exposed the R script using an HTTP server package like plumber, which allowed me to turn the R logic into an API. The R server ran locally and listened on a specific port (e.g., localhost:8000).

From the Next.js frontend, I made HTTP requests using fetch or axios to send user input (like x and y points) to the R backend. The backend would compute the spline equations and return the result as JSON, which I then rendered in the UI as a graph or equation display.

This setup taught me how to connect different languages via API calls and handle asynchronous communication between frontend and backend layers.


## API
I’ve had experience working with API calls in both frontend and backend contexts.

One example is my **Pokepal project**, where I integrated **Google OAuth for user login**. I used Firebase as the authentication layer and made API calls to Google's OAuth endpoint to handle the login flow. After authenticating the user, I fetched their basic profile data to personalize the experience.

I also made API calls to the **PokéAPI** to retrieve Pokémon data dynamically, like types, stats, and sprites, and then displayed them in the app. This taught me how to work with external APIs, handle async requests, manage loading/error states, and structure API responses on the frontend.

In terms of tools, I used `fetch` and `axios` to make the calls, and I structured the logic in a way that made it easy to update the UI based on loading or error states. I also made sure to handle edge cases, like failed authentication or API rate limits.
## Typescript
TypeScript adds **static typing** to JavaScript, which helps catch bugs earlier, makes code easier to understand, and improves developer experience — especially in larger codebases or teams.

TypeScript helps me write safer and more maintainable code. It catches common bugs early and gives me confidence when refactoring. In a team setting, it acts like built-in documentation, making it easier to understand how to use functions or data structures — especially in larger projects.

1. Type safety	Detects bugs at compile-time instead of at runtime.
2. Better autocompletion	IDEs like VS Code give smarter suggestions and error checking.
3. Easier refactoring	With explicit types, you can safely rename or refactor code.
4. Clearer documentation	Type annotations explain how functions and objects should be used.
5. Scales better	In large projects or teams, static types reduce miscommunication and misuse of data.



## Migrations and Seeds
Migrations are PHP files that **define or modify your database schema** — like creating tables, adding columns, or updating constraints.

Seeders let you **populate your tables with test or default data** — useful during development or testing.