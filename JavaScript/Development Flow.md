# Development Flow

## Overview

Here various development flows.

## Starting a new CSS file

Important considerations for starting a CSS project:

1. Reset all margins, paddings, etc for manual control.
2. Use `box-sizing: border-box`.
3. Use responsive CSS units.

## Vanilla TypeScript Project

1. Init a project and install TypeScript as a dev dependency:

        npm init -y
        npm install --save-dev typescript

2. Populate TypeScript config.
3. Use `tsc --watch`.
4. Run a local Python server to prevent CORS errors:

        python3 -m http.server 8000

        Alternatively, a node `live-server` package can be used.

5. Reload the browser manually so that a page is refreshed.

      To prevent the manual reload, use Vite.
