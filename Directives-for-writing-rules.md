## Directives

This page will describe the core "phylosophy" behind how I select and write rules for adblocking.

### Whitelists

- Rules should always be as strict as possible, avoiding using wildcards (`||`) that allow all subdomains to a given domain, unless strictly necessary.
- Regex rules should always include *start* (`^`) and *end* (`$`) positional operators, as to limit unwanted subdomain matches.
- All rules must include the `$important` operator to grant prioritization.

### Blacklists

- Rules must **never** include the `$important` operator as not to overrule whitelists.
- Use of wildcards (`||`) is prefered, so subdomains (dynamically generated or not) can be blocked.
    - If a specific subdomain must be unblocked, do it via whitelist, not deleting the deny rule.
- There is no problem in using broadly comprehensive regex deny rules, broken sites can be allowed via whitelists as required.