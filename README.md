Two bash scripts for migrating an Angular CLI workspace to Vite and wiring up Module Federation.

  ## Install

  ```bash
  git clone <repo> ~/scripts/angular-to-vite
  chmod +x ~/scripts/angular-to-vite/{ng-to-vite,mf}
  export PATH="$HOME/scripts/angular-to-vite:$PATH"
  ```

  Requires `pnpm`, `jq`, `perl`, `node`. Targets Angular 18+ with `@angular/build`.

  ## `ng-to-vite`

  Run from your Angular project root (where `angular.json` lives):

  ```bash
  ng-to-vite                 # convert to Vite
  ng-to-vite --zoneless      # also go zoneless
  ng-to-vite --federation    # also scaffold Module Federation (host)
  ng-to-vite --all           # both flags
  ```

  After it runs:

  ```bash
  pnpm dev          # vite dev server
  pnpm build        # vite build
  pnpm preview      # vite preview
  pnpm ng:build     # angular CLI build (still available)
  pnpm ng:serve     # angular CLI serve
  ```

  ## `mf`

  Configure Module Federation on a Vite-based project (run `ng-to-vite` first).

  ### Make this project a **remote**

  ```bash
  mf remote <name> [--port <num>]
  ```

  Writes `vite.config.ts`, scaffolds `src/app/remote.routes.ts` + a sample component, and exposes `./Routes` under federation name `<name>`. Default port: `5001`.

  ```bash
  mf remote mfe1 --port 5001
  ```

  ### Wire a **remote into a host**

  ```bash
  mf host <remote-name> [--entry <url>] [--path <route-path>]
  ```

  Adds the remote to `vite.config.ts`, creates the type shim in `src/remotes.d.ts`, and inserts a lazy route into `app.routes.ts`. Defaults: entry = `http://localhost:5001/remoteEntry.js`, path =
  `<remote-name>`.

  ```bash
  mf host mfe1 --entry http://localhost:5001/remoteEntry.js --path mfe1
  ```

  ## Typical flow

  ```bash
  # in the host project
  ng-to-vite --federation
  mf host mfe1 --entry http://localhost:5001/remoteEntry.js

  # in the remote project
  ng-to-vite
  mf remote mfe1 --port 5001

  # run both
  pnpm dev   # remote
  pnpm dev   # host
  ```