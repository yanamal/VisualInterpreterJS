This is a small JS library/utility for creating interactive visualizations of interpreting JS (ES5) code.

It is built on top of [JS-Interpreter](https://neil.fraser.name/software/JS-Interpreter/docs.html) (hence ES5).

To use, pull/import `visualize.js` and `visualize.css` into your HTML/JS files.

There are several demos that illustrate the visualizer functionality:

- [demo.html](https://yanamal.github.io/VisualInterpreterJS/demo.html) lets you control each step separately
- [async_demo.html](https://yanamal.github.io/VisualInterpreterJS/async_demo.html) shows interpreting code that calls asynchronous functions (`wait(ms)`, which pauses the interpreter until a timer fires) alongside synchronous ones that draw on a canvas.
- [end_to_end.html](https://yanamal.github.io/VisualInterpreterJS/end_to_end.html) is a little more elaborate, and runs several steps on one button click. It also illustrates controlling the DOM via the interpreted code.
- [persistent_demo.html](https://yanamal.github.io/VisualInterpreterJS/persistent_demo.html) uses one persistent `VisualInterpreter` for several separate runs (definitions, then calls), so state carries over between them; each run gets its own execution trace, which can step through code from earlier runs.

# What's this all about?

## An anecdote about intuition

When I was teaching introductory C++ programming at a camp for middle and high school kids, I found myself struggling to explain the concept of random seeds. I walked the kids through examples of how they are used, and what happens with different seeds vs. the same seed. But nothing really clicked until I said "It's just like the world seed in Minecraft: if you generate a world, and then give your friend the same seed, they can generate the same exact world." (this was at a time when Minecraft was everywhere).

That worked really well, the kids were able to understand and use the concept of random seeds after that. But why did that work? It wasn't exactly a metaphor. I just pointed out a place where they had **already** seen and manipulated the same concept under the same name, in a context that made sense to them.

But, again, why? Why did the idea of seeding random generators make sense to them in the context of Minecraft, and lead to a drastically better **intuition** than I've ever seen kids get by manipulating the same concept in the context of writing code? I think it's because in Minecraft:

- They were exposed to the concept of random seeds without having to immediately understand and manipulate it
- When they did choose to manipulate it, they were able to see the effect in a context they already had familiarity with.

By contrast, when people first learn random seeds in the context of learning C++, it is bundled together with the whole idea of generating random numbers, and is introduced as part of a constant stream of other new and unfamiliar ideas. The teacher usually explains the concept in words, and the expectation is then that the student will absorb these words into an understanding of what to actually do with the concept. Instead, they usually just learn "seeding" as part of the series of incantations they **must** do in order to solve particular problems that the teacher gives them.

## Building intuition about code structure

The goal of this visual interpreter library is to help learners **build intuition** about how code is structured, by exposing them to a visual representation of what happens when their code parses and runs. Similar to the Minecraft example, this intuition-building is meant to happen through gradual exposure, **without** immediately throwing all of the definitions and implications at the learner and expecting them to understand, through verbal explanations, the concepts of ASTs, execution stacks, order of operations, etc.

Specifically, this library:

- Visualizes parsing the code by going from text to structured AST (represented by wrapping the code text itself into nested HTML elements, and addding slight offsets to each nested "node")
- Visualizes executing the parsed, structured representation **node-by-node**
  - I think this is one of the most important differentiators from existing debuggers and visualizations like Python Tutor. Traditionally, execution is visualized **line-by-line**, with additional visualizations for memory state (variables, etc.). But many introductory coding problems are essentially one-liners, where **several** important things happen on a line of code. And variables are often learned in the middle of an introductory programming class. So until they get to variables and complex multi-line program flow, the learner is almost entirely unsupported in their goal of understanding what exactly is going on. **I think many learners get lost here**.
- Shows the intermediate values (and errors) **inline** with the code, not in a separate place with a reference line or arrow
- Visualizes the execution synchronously with the actual interpreter executing the code (not just showing an animation afterwards, which can lead to many confusing edge cases, e.g. when learners try to add interactivity to their code)
- Provides a "replay" tool to step forward and backward through a previous execution trace, e.g. to pinpoint places where things went wrong
