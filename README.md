# yogibaeren-weiterleitung

Forwards **yogibären.de** (`xn--yogibren-4za.de`) to **https://yogibaeren.de**, where the club's Kegel app runs (repository `theabysz89/kegelapp`).

GitHub Pages can serve only one domain per repository, so this tiny repository exists only for the second domain.

- `index.html` and `404.html`: identical pages that forward immediately (JavaScript keeps the rest of the address; a meta refresh is the fallback).
- `CNAME`: the domain this repository serves. Set under Settings > Pages > Custom domain.
- DNS at netcup: same records as yogibaeren.de (four A, four AAAA for `@`, `www` CNAME to `theabysz89.github.io.`).
