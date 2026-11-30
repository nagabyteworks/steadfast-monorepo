ubuntu@ip-172-31-34-38:/opt/steadfast$ ./deploy.sh
Fetching origin/main...
Already up to date.
Installing API dependencies and checking TypeScript...

added 170 packages, and audited 171 packages in 4s

18 packages are looking for funding
  run `npm fund` for details

14 vulnerabilities (4 moderate, 8 high, 2 critical)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.
npm warn install-scripts 1 package has install scripts not yet covered by allowScripts:
npm warn install-scripts   esbuild@0.28.2 (postinstall: node install.js)
npm warn install-scripts
npm warn install-scripts Run `npm install-scripts ls` to review, or `npm install-scripts approve <pkg>` to allow.

> steadfast-api@1.0.0 typecheck
> tsc --noEmit


removed 13 packages, and audited 158 packages in 2s

18 packages are looking for funding
  run `npm fund` for details

14 vulnerabilities (4 moderate, 8 high, 2 critical)

To address all issues, run:
  npm audit fix

Run `npm audit` for details.
npm warn install-scripts 1 package has install scripts not yet covered by allowScripts:
npm warn install-scripts   esbuild@0.28.2 (postinstall: node install.js)
npm warn install-scripts
npm warn install-scripts Run `npm install-scripts ls` to review, or `npm install-scripts approve <pkg>` to allow.
Installing frontend and WebSocket dependencies; checking TypeScript...
npm error code EUSAGE
npm error
npm error `npm ci` can only install packages when your package.json and package-lock.json or npm-shrinkwrap.json are in sync. Please update your lock file with `npm install` before continuing.
npm error
npm error Invalid: lock file's @types/node@26.6.6 does not satisfy @types/node@22.20.7
npm error Missing: @typescript-eslint/parser@8.74.0 from lock file
npm error Invalid: lock file's typescript@7.0.2 does not satisfy typescript@5.9.3
npm error Missing: @vitest/coverage-v8@2.1.9 from lock file
npm error Missing: vue-tsc@3.3.14 from lock file
npm error Invalid: lock file's undici-types@8.9.0 does not satisfy undici-types@6.21.0
npm error Missing: @typescript-eslint/scope-manager@8.74.0 from lock file
npm error Missing: @typescript-eslint/types@8.74.0 from lock file
npm error Missing: @typescript-eslint/typescript-estree@8.74.0 from lock file
npm error Missing: @typescript-eslint/visitor-keys@8.74.0 from lock file
npm error Missing: @typescript-eslint/project-service@8.74.0 from lock file
npm error Missing: @typescript-eslint/tsconfig-utils@8.74.0 from lock file
npm error Missing: minimatch@11.0.9 from lock file
npm error Missing: tinyglobby@0.2.17 from lock file
npm error Missing: ts-api-utils@2.5.0 from lock file
npm error Missing: eslint-visitor-keys@5.0.1 from lock file
npm error Missing: @ampproject/remapping@2.3.0 from lock file
npm error Missing: @bcoe/v8-coverage@0.2.3 from lock file
npm error Missing: istanbul-lib-coverage@3.2.2 from lock file
npm error Missing: istanbul-lib-report@3.0.1 from lock file
npm error Missing: istanbul-lib-source-maps@5.0.6 from lock file
npm error Missing: istanbul-reports@3.2.0 from lock file
npm error Missing: magicast@0.3.5 from lock file
npm error Missing: test-exclude@7.0.2 from lock file
npm error Missing: @jridgewell/gen-mapping@0.3.13 from lock file
npm error Missing: @jridgewell/trace-mapping@0.3.31 from lock file
npm error Missing: @jridgewell/resolve-uri@3.1.3 from lock file
npm error Missing: make-dir@4.0.0 from lock file
npm error Missing: html-escaper@2.0.2 from lock file
npm error Missing: @istanbuljs/schema@0.1.6 from lock file
npm error Missing: glob@10.5.0 from lock file
npm error Missing: minimatch@10.2.6 from lock file
npm error Missing: fdir@6.5.0 from lock file
npm error Missing: picomatch@4.0.7 from lock file
npm error Missing: @volar/typescript@2.4.30 from lock file
npm error Missing: @vue/language-core@3.3.14 from lock file
npm error Missing: @volar/language-core@2.4.30 from lock file
npm error Missing: @volar/language-service@2.4.30 from lock file
npm error Missing: path-browserify@1.0.1 from lock file
npm error Missing: vscode-uri@3.2.0 from lock file
npm error Missing: @volar/source-map@2.4.30 from lock file
npm error Missing: vscode-languageserver-protocol@3.18.7 from lock file
npm error Missing: vscode-languageserver-textdocument@1.0.16 from lock file
npm error Missing: alien-signals@3.2.1 from lock file
npm error Missing: muggle-string@0.4.1 from lock file
npm error Missing: vscode-jsonrpc@10.0.2 from lock file
npm error Missing: vscode-languageserver-types@3.18.6 from lock file
npm error Missing: @isaacs/nonrecursive-glob-match@1.1.0 from lock file
npm error Missing: brace-expansion@5.1.2 from lock file
npm error Missing: balanced-match@4.0.4 from lock file
npm error Missing: foreground-child@3.3.1 from lock file
npm error Missing: jackspeak@3.4.3 from lock file
npm error Missing: minimatch@9.0.9 from lock file
npm error Missing: package-json-from-dist@1.0.1 from lock file
npm error Missing: path-scurry@1.11.1 from lock file
npm error Missing: signal-exit@4.1.0 from lock file
npm error Missing: @isaacs/cliui@8.0.2 from lock file
npm error Missing: @pkgjs/parseargs@0.11.0 from lock file
npm error Missing: string-width@5.1.2 from lock file
npm error Missing: string-width-cjs@4.2.3 from lock file
npm error Missing: strip-ansi@7.2.0 from lock file
npm error Missing: strip-ansi-cjs@6.0.1 from lock file
npm error Missing: wrap-ansi@8.1.0 from lock file
npm error Missing: wrap-ansi-cjs@7.0.0 from lock file
npm error Missing: eastasianwidth@0.2.0 from lock file
npm error Missing: emoji-regex@9.2.2 from lock file
npm error Missing: ansi-regex@6.6.0 from lock file
npm error Missing: ansi-styles@6.2.3 from lock file
npm error Missing: brace-expansion@5.1.2 from lock file
npm error Missing: balanced-match@4.0.4 from lock file
npm error Missing: brace-expansion@2.1.8 from lock file
npm error Missing: balanced-match@1.0.2 from lock file
npm error
npm error Clean install a project
npm error
npm error Usage:
npm error npm ci
npm error
npm error Options:
npm error [--install-strategy <hoisted|nested|shallow|linked>] [--legacy-bundling]
npm error [--global-style] [--omit <dev|optional|peer> [--omit <dev|optional|peer> ...]]
npm error [--include <prod|dev|optional|peer> [--include <prod|dev|optional|peer> ...]]
npm error [--strict-peer-deps] [--foreground-scripts] [--ignore-scripts]
npm error [--allow-directory <all|none|root>] [--allow-file <all|none|root>]
npm error [--allow-git <all|none|root>] [--allow-remote <all|none|root>]
npm error [--allow-scripts <package-list> [--allow-scripts <package-list> ...]]
npm error [--strict-allow-scripts] [--dangerously-allow-all-scripts] [--no-audit]
npm error [--no-bin-links] [--no-fund] [--dry-run]
npm error [-w|--workspace <workspace-name> [-w|--workspace <workspace-name> ...]]
npm error [--workspaces] [--include-workspace-root] [--install-links]
npm error
npm error   --install-strategy
npm error     Sets the strategy for installing packages in node_modules.
npm error
npm error   --legacy-bundling
npm error     Instead of hoisting package installs in `node_modules`, install packages
npm error
npm error   --global-style
npm error     Only install direct dependencies in the top level `node_modules`,
npm error
npm error   --omit
npm error     Dependency types to omit from the installation tree on disk.
npm error
npm error   --include
npm error     Option that allows for defining which types of dependencies to install.
npm error
npm error   --strict-peer-deps
npm error     If set to `true`, and `--legacy-peer-deps` is not set, then _any_
npm error
npm error   --foreground-scripts
npm error     Run all build scripts (ie, `preinstall`, `install`, and
npm error
npm error   --ignore-scripts
npm error     If true, npm does not run scripts specified in package.json files.
npm error
npm error   --allow-directory
npm error     Limits the ability for npm to install dependencies from directories.
npm error
npm error   --allow-file
npm error     Limits the ability for npm to install dependencies from tarball files.
npm error
npm error   --allow-git
npm error     Limits the ability for npm to fetch dependencies from git references.
npm error
npm error   --allow-remote
npm error     Limits the ability for npm to fetch dependencies from urls.
npm error
npm error   --allow-scripts
npm error     Comma-separated list of packages whose install-time lifecycle scripts
npm error
npm error   --strict-allow-scripts
npm error     If `true`, turn the install-script policy from a warning into a hard
npm error
npm error   --dangerously-allow-all-scripts
npm error     If `true`, bypass the `allowScripts` policy entirely and run every
npm error
npm error   --audit
npm error     When "true" submit audit reports alongside the current npm command to the
npm error
npm error   --bin-links
npm error     Tells npm to create symlinks (or `.cmd` shims on Windows) for package
npm error
npm error   --fund
npm error     When "true" displays the message at the end of each `npm install`
npm error
npm error   --dry-run
npm error     Indicates that you don't want npm to make any changes and that it should
npm error
npm error   -w|--workspace
npm error     Enable running a command in the context of the configured workspaces of the
npm error
npm error   --workspaces
npm error     Set to true to run the command in the context of **all** configured
npm error
npm error   --include-workspace-root
npm error     Include the workspace root when workspaces are enabled for a command.
npm error
npm error   --install-links
npm error     When set file: protocol dependencies will be packed and installed as
npm error
npm error
npm error aliases: clean-install, ic, install-clean, isntall-clean
npm error
npm error Run "npm help ci" for more info
npm error A complete log of this run can be found in: /home/ubuntu/.npm/_logs/2026-11-30T17_22_05_028Z-debug-0.log
Deployment failed. Services or files may be partially updated; inspect them before retrying.
ubuntu@ip-172-31-34-38:/opt/steadfast$ 