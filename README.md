# threads-demo

Python threads in the browser: https://derthorsten.github.io/threads-demo/

CPython 3.14 from [emscripten-forge](https://github.com/emscripten-forge/recipes),
built with emscripten pthreads. `numpy` and `regex` are side modules built with
`-pthread` too. The interpreter runs on its own thread; every
`threading.Thread` is a real thread (a web worker sharing the wasm memory).

This is an experiment, not a supported build.

## How it is hosted

Threads need `SharedArrayBuffer`, which browsers only enable on cross-origin
isolated pages (COOP / COEP response headers). GitHub Pages cannot send custom
headers, so `coi-serviceworker.js`
([gzuidhof/coi-serviceworker](https://github.com/gzuidhof/coi-serviceworker), MIT)
adds them from a service worker. The page reloads itself once on the first visit.

On a host that can set headers (Cloudflare Pages, Netlify, ...) the service
worker is not needed:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

## Files

| file | |
|---|---|
| `index.html` | the page |
| `demo.py` | the default script |
| `python.js`, `python.wasm` | the interpreter (main module) |
| `python.data` | python stdlib, numpy and regex (emscripten file package) |
| `coi-serviceworker.js` | cross-origin isolation for GitHub Pages |
| `vs/` | [Monaco editor](https://github.com/microsoft/monaco-editor) 0.52.2 (`min/vs` without the language services, MIT). Vendored so that it is same-origin; without it the page falls back to a textarea. |

The files are the output of the `python-threads-demo` recipe in the
emscripten-forge recipes repository (branch `threads`):

```
pixi run -e rattler-build-env build-threads-python-deps
pixi run -e rattler-build-env build-threads-pkg recipes/recipes_wasm/python
pixi run -e rattler-build-env build-threads-pkg recipes/recipes_wasm/regex "--test skip"
pixi run -e rattler-build-env build-threads-pkg recipes/recipes_wasm/numpy "--test skip"
pixi run -e rattler-build-env build-threads-pkg recipes/recipes_wasm/python-threads-demo
```

## Known limitations

- The threaded numpy has no OpenBLAS (bundled BLAS / LAPACK fallbacks).
- The JS call trampoline is used, so JSPI stack switching does not work.
- Works in Chromium and Firefox. WebKit / Safari does not work yet (the page
  becomes cross-origin isolated but python never produces output).
