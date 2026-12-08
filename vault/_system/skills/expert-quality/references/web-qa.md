# Website and web application checklist

The main chat does the screen and interaction checks with the browser panel (with permission under #32); the agent relies on the screenshots given and on the output of `page_audit.py`. Visual design and WCAG measurements are in `expert-design` → `references/audit.md`; they are not repeated here.

| Check | How | Severity | Source |
|---|---|---|---|
| Console errors, failed network requests (a request that looks "successful" but fails) | Console and network log while browsing | High | anthropics/skills webapp-testing (Apache-2.0) |
| Broken links, 404, deep links | The links on the site; open every route directly | High | exploration heuristic |
| Form validation | Invalid and boundary values in every field; `required`, `minlength`, `min/max/step`, `type`, `pattern`; an empty optional field is valid | High | MDN Form validation |
| Client-side validation is not security | Submit with `novalidate`; does the server reject it too (sign → reviewer) | High | MDN Form validation |
| Error messages | Clear, next to the field, not tied to color alone, announced to screen readers | Medium | MDN; W3C WAI |
| Loading, empty, error states | Zero items, no network, a slow network, interrupting an operation halfway | High | exploration heuristic |
| Mobile and browsers | 320 px width, 200% zoom, at least two browser engines | Medium | MDN Testing introduction |
| Quick accessibility pass | Page title, alt text, heading order, contrast, text resizing, keyboard and focus, form labels, moving content, captions, unstyled order | High | W3C WAI "Easy Checks" (not exhaustive) |
| Performance | Core Web Vitals "good" thresholds: LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1; at the 75th percentile of page loads, mobile and desktop separately. INP replaced FID. If you cannot measure, write no number | Medium | web.dev/articles/vitals (last updated 31 October 2024) |
| Business logic | Circumventing the workflow (skipping steps), usage limits, file upload | Medium | OWASP WSTG BUSL (CC BY-SA 4.0) |
| Does the error page leak information | Cause an error on purpose: are a stack trace, file paths, versions visible (sign → reviewer) | Medium | OWASP WSTG ERRH |
| Page language and title | `<html lang>`, a meaningful `<title>` | Medium | WCAG 3.1.1, 2.4.2 |
| Third-party content | External `<script>`, `<iframe>`, fonts; for the legal side `expert-legal` | Medium | MDN third-party cookies |
