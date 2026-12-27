# Administrative architecture

[Back to project](../README.md)

## Final administrative scope

I established three normal administrative units. India Douglas received Helpdesk Administrator at Finance and IT scope, not at directory scope. Assigned membership defines the Finance and IT user populations, while Sales is dynamically populated from the department attribute.

![Final administrative architecture](../diagrams/final-rbac-architecture.png)

The solid green edges represent the two role assignments, not possession of unrestricted rights over every user. The dashed red edge represents absence of Sales delegation. The disabled contractor was an IT AU member, but his password reset remained denied. India herself is also an IT member; no self-reset claim is made.

## Incident decision flow

I treated the initial failure as a scope mismatch, corrected the missing scope, and used an enabled comparison account when the contractor reset still failed. The diagram shows my actual decision sequence and closing validation rather than claiming a successful contractor password reset.

![Incident reproduction and least-privilege remediation](../diagrams/incident-resolution-flow.png)

## Source files

I retained editable Graphviz DOT source files for both diagrams:

- [Final RBAC architecture](../diagrams/final-rbac-architecture.dot)
- [Incident decision flow](../diagrams/incident-resolution-flow.dot)

To regenerate the PNG diagrams locally with Graphviz:

```bash
dot -Tpng diagrams/final-rbac-architecture.dot -o diagrams/final-rbac-architecture.png
dot -Tpng diagrams/incident-resolution-flow.dot -o diagrams/incident-resolution-flow.png
```
