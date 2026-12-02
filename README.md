# pmcm

Python Markdown Content Manager.

This is a desktop wiki tool to manage notes and files,
inspired by [TiddlyWiki classic](https://classic.tiddlywiki.com/).

The content is written in
[markdown](https://daringfireball.net/projects/markdown/syntax).

Each page of markdown text is stored in separate files in the `data/pages/` directory.

Non-markdown files can be "uploaded" and stored in the `media/` directory structure.

Tested on Debian 13.

## Setup

1. `curl -LsSf https://astral.sh/uv/install.sh | sh` Install `uv`.
1. `git clone https://github.com/ahernp/pmcm.git`
1. `cd pmcm`
1. `cp -r initial_content/data .` Initialise `data` directory.
1. `cp -r initial_content/media .` Initialise `media` directory.
1. `uv run server -p 8089` Start server (change port if already in use).
1. Visit <http://127.0.0.1:8089> to use Wiki tool.

Read the [Help](http://127.0.0.1:8089/pages/Help) page in wiki for instructions on how to use the tool.
