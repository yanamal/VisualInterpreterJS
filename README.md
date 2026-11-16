This is a small JS library/utility for creating interactive visualizations of interpreting JS (ES5) code.

It is built on top of [JS-Interpreter](https://neil.fraser.name/software/JS-Interpreter/docs.html) (hence ES5).

To use, pull/import `visualize.js` and `visualize.css` into your HTML/JS files.

There are several demos that illustrate the visualizer functionality:

- [demo.html](https://yanamal.github.io/VisualInterpreterJS/demo.html) lets you control each step separately
- [async_demo.html](https://yanamal.github.io/VisualInterpreterJS/async_demo.html) shows interpreting code that calls asynchronous functions (`wait(ms)`, which pauses the interpreter until a timer fires) alongside synchronous ones that draw on a canvas.
- [end_to_end.html](https://yanamal.github.io/VisualInterpreterJS/end_to_end.html) is a little more elaborate, and runs several steps on one button click. It also illustrates controlling the DOM via the interpreted code.
- [persistent_demo.html](https://yanamal.github.io/VisualInterpreterJS/persistent_demo.html) uses one persistent `VisualInterpreter` for several separate runs (definitions, then calls), so state carries over between them; each run gets its own execution trace, which can step through code from earlier runs.
