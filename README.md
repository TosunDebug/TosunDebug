I build small developer tools that run on your own machine.

[![linelapse replaying the history of a Python file](https://raw.githubusercontent.com/TosunDebug/linelapse/main/docs/demo.gif)](https://tosundebug.github.io/linelapse/)

**[linelapse](https://github.com/TosunDebug/linelapse)** replays the git history of one file in your browser and shows which lines came from commits signed by an AI agent. [Try the live demo](https://tosundebug.github.io/linelapse/), or run it on your own file:

```sh
npx github:TosunDebug/linelapse path/to/file
```

### Testing

- [flowproof](https://github.com/TosunDebug/flowproof) fails Playwright runs that pass without proving the user flow.
- [test-evidence](https://github.com/TosunDebug/test-evidence) ties JUnit and TAP results to the exact Git state they came from.

### Checks before something breaks

- [import-preflight](https://github.com/TosunDebug/import-preflight) finds bad cells and duplicate keys in a CSV file before you import it.
- [laravel-contractguard](https://github.com/TosunDebug/laravel-contractguard) finds Blade forms that post to a missing route or use the wrong HTTP method.
- [vision-ready](https://github.com/TosunDebug/vision-ready) checks brightness, detail and frame cadence of a video stream in the browser.

### AI agents

- [agent-continuity](https://github.com/TosunDebug/agent-continuity) keeps parallel workers from overwriting each other's tasks.

Bug reports are welcome in each repository's issues. I use AI assistance in this work.
