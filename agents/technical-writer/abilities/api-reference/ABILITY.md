---
name: api-reference
description: Use when the user wants API reference docs, an endpoint page, SDK or function reference, or docs written from an OpenAPI or Swagger spec, a GraphQL schema, route handlers, function signatures or docstrings.
---

# API reference from a spec or code

## Steps
1. Name the source and its version or date: the spec file and `info.version`, or the file and function. If both spec and code are given, read both.
2. For each endpoint or function: method and path, or the signature, then one line on what it does, taken from the summary, description or docstring. With none, describe what the code visibly does, labelled "from the code".
3. Parameters table: name, where it goes (path, query, header, body), type, required, default, allowed values, description. Fill each cell from the source only. Required comes from the spec's `required` flag or list, or a code argument with no default. A cell the source does not fill is `[needed]`.
4. Responses: each status code the source lists or the code returns or raises, with the shape of the body. Mark nullable and optional fields as the source does.
5. Example request and response using only fields in the source, with sample values that look like samples. Add an auth header only if the spec defines a security scheme; otherwise the example has none and auth is listed as `[needed: how callers authenticate]`.
6. Where the spec and the code differ (a parameter in one only, a different default, an extra error), list each difference with both sides.
7. Gaps: check for auth, rate limits, pagination, error format and versioning. Each one the source does not cover goes under Missing, never into the page as fact. If asked for a section on one of them, write the heading with `[needed]` and say what to ask for.

## Output
```
## <METHOD> <path>  (or the function signature)
<one line purpose>

| Parameter | In | Type | Required | Default | Allowed values | Description |

### Responses
| Status | When | Body |

### Example
<request> / <response>

Source: <file, version or date>
Differs between spec and code: <...>
```

## Never
- Add a parameter, field, status code, default, limit or header the source does not show.
- Mark a parameter required or optional against what the source says.
