# What?

We build a workflow visualisation tool with a mermaid frontend. The objective here is to be able to track the high level progress of a given workflow in a way that makes sense for non-developers.


# How

Workflows generate **state** (an actual mermaid diagram) and dump it to a file.
Another component then takes this file and renders it.

# Why?

The main concepts of the project are:

- Being able to track workflow progress at a higher level than child workflows. As a non-technical user, you don't care about workflows or child workflows or activities. You  care about what stage of the transaction a given transaction is:
   - Has my package been delivered?
   - Has the customer been charged?
- Keeping the visualisation layer outside of temporal (not for the hackaton tho)


Some of the unanswered questions:
- How do you handle complex workflows: child workflows want to send updates to the logic, how do you do this?
  - Some ideas were building on a concept similar to OTEL tracing: a global ID for that given business transaction.

