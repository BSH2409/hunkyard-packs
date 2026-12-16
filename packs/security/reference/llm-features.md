---
surface: security
tier: prompt
languages: all
---

- [authorize-tool-calls-in-code] Check the end user's permission for the action and target resource inside each tool handler instead of instructing the model to refuse.
- [bind-tool-identity-from-session] Take the acting user, tenant and account identifiers in a tool handler from the authenticated session instead of from model-supplied tool arguments.
  prefer: def get_orders(args, session): return orders.for_user(session.user_id, status=args["status"])
  avoid: def get_orders(args): return orders.for_user(args["user_id"], status=args["status"])
- [filter-retrieval-by-user-access] Apply the requesting user's tenant and document permissions as a filter in the retrieval query instead of retrieving with service access and asking the model to withhold results.
  prefer: index.query(vector, top_k=8, filter={"tenant_id": session.tenant_id})
  avoid: index.query(vector, top_k=8)
- [handle-model-output-as-untrusted] Treat model output and tool-call arguments as untrusted input when they reach SQL, HTML, a shell, a file path or an outbound request.
- [confirm-consequential-tool-calls] Require the user's approval in application code, shown with the exact tool arguments, before executing a tool call that sends, pays, deletes, publishes or changes access.
- [expose-narrow-tools] Define tools as fixed operations with typed parameters instead of exposing a general shell, raw-SQL, arbitrary-URL fetch or generic HTTP tool to the model.
  prefer: tools = [lookup_order(order_id), list_open_invoices(limit)]
  avoid: tools = [run_sql(query), http_request(method, url, body)]
- [gate-exfiltration-paths] Remove outbound-communication tools, or gate each call on user approval, in an agent run that both reads untrusted content and can access private data.
- [block-auto-loading-urls-in-model-output] Strip or proxy images and other auto-loading URLs outside an allowlisted set of hosts when rendering model-produced Markdown or HTML.
  prefer: renderMarkdown(reply, { allowedImageHosts: trustedHosts, html: false })
  avoid: container.innerHTML = marked.parse(reply)
- [sandbox-model-generated-code] Run model-generated code in a sandbox without host filesystem, credentials or network access instead of passing it to `eval`, `exec` or a host shell.
- [keep-secrets-out-of-model-context] Hold API keys, connection strings and credentials in the tool handler that uses them instead of placing them in a system prompt, tool description or tool result.
- [isolate-conversation-state-per-user] Key conversation history, agent memory and prompt or response caches by the authenticated user and tenant.
  prefer: cache_key = (session.tenant_id, session.user_id, model, sha256(prompt))
  avoid: cache_key = sha256(prompt)
- [validate-model-structured-output] Validate model output that code acts on against a schema with enumerated values, and reject a failed, truncated or refused response instead of repairing or partly using it.
