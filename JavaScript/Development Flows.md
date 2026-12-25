# Development Flows

## Vanilla TypeScript Project

1. Init a project and install TypeScript as a dev dependency:

        npm init -y
        npm install --save-dev typescript

2. Populate the TypeScript config.
3. Use `tsc --watch`.
4. Run a local Python server to prevent CORS errors:

        When you open a file directly (file:/// scheme), a browser creates an opaque origin.
        Then, when you request a different file, the file will have a different opaque origin.
        Therefore, the browser triggers a CORS error.
        So, use:

        python3 -m http.server 8000

        Alternatively, a node `live-server` package can be used.
        Alternatively, Vite can be used.

5. Reload the browser manually so that a page is refreshed.

        Alternatively, Vite can be used.
