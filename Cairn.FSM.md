# Cairn.FSM

> **This page is a redirect.** The FSM (hierarchical state machine) is now a sub-namespace of `Cairn-Flow-1.0`, not a standalone lib. See **[[Cairn.Flow]]** for the current API.

Reach it as `Cairn.Flow.FSM:New({ initial = "...", states = {...} })`. Drive with `:Send(event, ...)`. Full reference: [[Cairn.Flow#fsm-hierarchical-state-machine|Cairn.Flow → FSM]].

Note: Cairn-Flow's FSM is hierarchical (composite states with their own `initial` substate + LCA-based transitions). If you're looking for a flat FSM, model it as a single-level hierarchy.
