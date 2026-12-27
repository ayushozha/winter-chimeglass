# Chimeglass

Teach a browser what your doorbell sounds like and turn a two-second sound into a large, local visual cue.

[Open Chimeglass](https://winterlabs.srv1165436.hstgr.cloud/chimeglass/) · [Watch the 128-second film](https://winterlabs.srv1165436.hstgr.cloud/chimeglass/watch.html) · [Read the project notes](projects/chimeglass/README.md)

[![Chimeglass film poster](projects/chimeglass/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/chimeglass/watch.html)

Built for [AGENTRA 2K26](https://agentra-2k26.devpost.com/). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/chimeglass/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/chimeglass/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py chimeglass
```

To test the hosted app and film playback, run `python test/flows.py chimeglass --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/chimeglass/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/6d59c5ad22a8490eae3e2682dff18a3dbb163e30/projects/chimeglass/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/6d59c5ad22a8490eae3e2682dff18a3dbb163e30/motion/chimeglass) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/chimeglass.mp4). The film’s SHA-256 digest is `8ee3c47776e50761bf9f42f653c17a3c45708a09e4298c81a83940d47d4723cb`.
