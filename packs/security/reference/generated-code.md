---
surface: security
tier: prompt
languages: all
---

- [confirm-package-in-registry] Confirm that a package name exists in the ecosystem's official registry before writing an import or install command for a package the project does not already use.
- [match-package-to-intended-project] Check that a package's registry publisher and linked source repository belong to the intended project when the name came from memory or resembles a more popular package.
- [add-dependency-through-package-manager] Add a dependency with the package manager's add command so the manifest and lockfile record a resolved version instead of hand-writing a version from memory.
  prefer: npm install zod
  avoid: hand-edit "zod": "^3.20.0" into package.json
- [strip-example-shortcuts] Replace disabled certificate checks, wildcard CORS origins, wildcard permissions and sample credentials with the project's configured values when adapting code from an example or fixture.
  prefer: requests.get(url, timeout=10)
  avoid: requests.get(url, timeout=10, verify=False)
- [fail-closed-stubs] Make a stubbed authorization, validation or signature check deny or raise until it is implemented instead of returning success.
  prefer: def can_access(user, doc): raise NotImplementedError("authorization")
  avoid: def can_access(user, doc): return True  # TODO
- [fail-on-missing-secret] Fail at startup when a required secret or key is unset instead of falling back to a literal default.
  prefer: signing_key = require_env("SIGNING_KEY")
  avoid: signing_key = env.get("SIGNING_KEY", "dev-default")
- [carry-controls-through-rewrite] Carry every existing validation, authorization check and security setting through a rewrite or refactor unless the request names its removal.
- [use-framework-security-mechanisms] Use the framework's built-in session handling, CSRF protection and output escaping instead of a custom implementation when generating web code.
- [default-debug-off] Read debug, verbose-error and auto-reload switches from configuration that defaults to off in generated entry points and scaffolding.
  prefer: app.run(debug=settings.debug)
  avoid: app.run(debug=True)
- [bind-loopback-by-default] Bind generated development servers, datastores and admin interfaces to the loopback address, unless they run in a container or the task calls for network exposure.
  prefer: server.listen(port, "127.0.0.1")
  avoid: server.listen(port, "0.0.0.0")
- [write-nonfunctional-placeholders] Write a value the user has to supply as a visibly invalid placeholder such as `<API_KEY>` instead of a realistic-looking sample value.
- [pin-images-and-actions-by-digest] Pin container base images by digest and third-party CI actions by full commit SHA instead of a mutable tag, looking the value up rather than recalling it.
  prefer: uses: actions/checkout@<full commit SHA>  # v4.2.2
  avoid: uses: actions/checkout@v4
