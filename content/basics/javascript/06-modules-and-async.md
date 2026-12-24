---
title: Modules and asynchronous code
order: 6
summary: ES modules (import/export), then callbacks, Promises and async/await - how JavaScript waits without blocking.
---

Two limits appear as soon as a program grows. One file becomes too long to navigate, and one line that waits for a network reply would freeze everything else. JavaScript answers the first with **modules**, which split code across files with explicit imports and exports, and the second with **asynchronous** code, which starts slow work and continues with other work until the result is ready.

## Modules

In the ES module system, each file is a **module** with its own scope: a `const` or `class` declared in one file is invisible to every other file unless it is exported. `export` marks a declaration as available to other modules, and `import` binds names from another module by its path. A module may have any number of **named exports**, imported inside braces by their exact names, and at most one **default export**, imported without braces under any name you choose. Prefer named exports: a typo in a named import is reported as an error, and editors can rename them reliably.

Imports are resolved before any code runs. The engine reads the `import` lines of the starting file, loads those files, reads their imports, and so on, and only then executes the modules, each exactly once, however many files import it. Every importer receives the same exports, so a module is a natural home for shared state such as a configuration object. Because the linking happens first, importing a name that the other file does not export stops the program before its first line executes. In Node, a relative path must include the file extension: `"./shapes.js"`, not `"./shapes"`.

```js
// shapes.js
export class Circle { /* ... */ }
export const PI = 3.14159;
export default function area(shape) { return shape.area(); }

// main.js
import area, { Circle, PI } from "./shapes.js";
```

Tell the runtime that a file is an ES module: in Node, use the `.mjs` extension or put `"type": "module"` in `package.json`; in the browser, write `<script type="module">`. Node also has an older module system, CommonJS, which uses `require(...)` and `module.exports` and which you will meet in existing projects. Recent versions of Node recognise `import` syntax in a plain `.js` file on their own, but declaring the type removes the guesswork and works on every version.

## Asynchronous code

JavaScript runs your code on a single thread: one function at a time, each running until it returns. A timer, a network request or a file read can take milliseconds or seconds, and if the thread waited for it, nothing else could run, and in a browser the page would stop responding. Slow operations are therefore handed to the runtime (the browser or Node), which does the waiting outside your code. When the operation finishes, the runtime puts a function of yours in a queue. The **event loop** takes the next function from that queue whenever the thread is idle and runs it. Your code never runs in two places at once, so one long calculation still blocks everything behind it.

A **Promise** is an object that stands for a result that does not exist yet. It starts **pending** and later becomes either **fulfilled** with a value or **rejected** with an error, once, and never changes again. `await promise` may be used inside a function declared `async`: it suspends that one function, hands the thread back to the event loop, and resumes the function with the fulfilled value when the promise settles. If the promise is rejected, `await` throws the error at that line, so an ordinary `try`/`catch` handles it. An `async` function always returns a promise, which is fulfilled with whatever the function returns.

```javascript
const wait = (ms, value) => new Promise((resolve) => setTimeout(() => resolve(value), ms));

function fetchUser(id) {
  return wait(50, { id, name: id === 1 ? "Ada" : "Bob" });   // pretend network call
}

async function main() {
  console.log("start");
  const user = await fetchUser(1);                 // pause this function, not the program
  console.log("got", user.name);

  const both = await Promise.all([fetchUser(1), fetchUser(2)]);   // run in parallel
  console.log("both:", both.map((u) => u.name).join(" & "));

  try {
    await Promise.reject(new Error("server down"));
  } catch (e) {
    console.log("caught:", e.message);
  }
}

main().then(() => console.log("done"));
console.log("this line runs before 'got Ada' - main() is waiting");
```

Follow the order of the output. Calling `main()` runs it up to the first `await`: it prints `start`, starts a 50 ms timer, and suspends, returning a pending promise. The top-level code continues and prints the line about running before `got Ada`. About 50 ms later the timer fires, `main` resumes and prints `got Ada`. `Promise.all` receives two promises whose timers are already running side by side, so it finishes after roughly 50 ms, not 100, and yields an array of both results: `both: Ada & Bob`. The rejected promise makes `await` throw, the `catch` prints `caught: server down`, `main` returns, its promise is fulfilled, and the `then` callback prints `done`.

## Order of execution

The event loop has two queues with different priority. Callbacks from timers and input/output wait in the task queue. Continuations of promises, which include the rest of an `async` function after an `await`, wait in the **microtask** queue, and the engine empties that queue completely each time the currently running code finishes, before it takes the next task. A promise that is already fulfilled therefore still does not run its callback immediately: the callback runs after the current code completes, and before any timer.

This rule explains output that otherwise looks out of order, and it has a cost you should know. Every `await` gives up the thread at least until the current code finishes, so a variable shared with other code can change between the line before an `await` and the line after it. Read the program below, write down the order you expect, then run it.

```javascript
console.log("1 sync");
setTimeout(() => console.log("4 timer"), 0);
Promise.resolve().then(() => console.log("3 microtask"));
console.log("2 sync");
```

The output is `1 sync`, `2 sync`, `3 microtask`, `4 timer`. Both synchronous lines run first because nothing queued can start until the script finishes. The promise callback runs next from the microtask queue, and the timer, although its delay is 0 ms, comes last.

## Errors you will hit first

The commonest mistake raises no error: calling a function that returns a promise without `await`. The call returns a promise, not the value, so `const user = fetchUser(1); console.log(user.name)` prints `undefined`, and printing `user` shows `Promise { <pending> }`. Whenever you see a promise where you expected data, an `await` is missing. The reverse mistake is a syntax error: `await` inside a function that is not declared `async` produces the first message below. Add `async` to the function, and remember that its callers must then `await` it too.

The second message comes from an import of a name that the other file does not export; check the spelling, and whether the export is the default one, which takes no braces. The third comes from a wrong path or a missing file extension, and it includes the full path that Node tried. A rejected promise that no `catch` ever handles prints the error and ends the Node process with exit code 1, so wrap awaited calls that can fail in `try`/`catch`.

```text
SyntaxError: await is only valid in async functions and the top level bodies of modules
SyntaxError: The requested module './shapes.js' does not provide an export named 'Circle'
Error [ERR_MODULE_NOT_FOUND]: Cannot find module '/project/shape.js' imported from /project/main.js
```

On older versions of Node, and in a browser script tag without `type="module"`, an `import` line fails with `SyntaxError: Cannot use import statement outside a module`. The fix is the declaration described in the Modules section. Methods of a class can be `async` too, which you will see in the projects.

You now know enough JavaScript for the OOP chapters. Start with **Why OOP?**
