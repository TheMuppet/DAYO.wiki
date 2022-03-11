## Deno <img src="https://img.shields.io/badge/-ffffff?style=flat-square&logo=Deno&logoColor=000000" />

DAYO is built on the [Deno](https://deno.land) runtime for TypeScript and JavaScript. Deno is well known for its security by default approach and default support for TypeScript. Which sets it apart from the Node.js runtime and the npm package manager. Especially the security practice was a leading factor for choosing Deno for this project.
This decision comes with a few drawbacks, as Deno has not yet the same amount of modules built by a third party as npm does. This affected us during our decision-making. We found a module in the library missing, which is essential to our app. But instead of choosing Node.js over Deno, we decided to implement the module ourselves and release it as well to grow the Deno module support.

## Svelte <img src="https://img.shields.io/badge/-FF3E00?style=flat-square&logo=Svelte&logoColor=ffffff" />

Choosing [Svelte](https://svelte.dev) as a frontend framework was easy. Since Deno comes with its integrated TypeScript compiler, we can simply build on top of it using Svelte keeping it consistent. Therefore less overhead and boilerplate is required, thus making the development experience more lightweight. 
Svelte also simplifies the project structure and complexity because styling, content, and scripts are capsulated in one file per component.

There is no first-party svelte module for Deno but [snel](https://deno.land/x/snel) does the job.

## MongoDB <img src="https://img.shields.io/badge/-47A248?style=flat-square&logo=MongoDB&logoColor=ffffff" />

Searching through the Deno subreddit, we noticed there was no simple solution to use a relational database. The support for NoSQL databases is more advanced, and most are open source as well. The decision to use [MongoDB](https://www.mongodb.com) is based on the fact that the development team has training using the technology. Also, the JSON-like data structure and interaction methods help make the project beginner-friendly for newer developers to join.

## Heroku <img src="https://img.shields.io/badge/-430098?style=flat-square&logo=heroku&logoColor=ffffff" />

