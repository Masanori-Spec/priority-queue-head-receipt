# PriorityQueueHeadReceipt

[配布ZIPをダウンロード](./PriorityQueueHeadReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline migration review of Java PriorityQueue copy ordering, equality-based removal and head operations.

A queue of synthetic jobs has an explicit urgency comparator. Copying it with new PriorityQueue<>(queue) preserves that comparator; copying a Collection reference to the same actual PriorityQueue also does. But wrapping it in an ArrayList before construction loses the explicit comparator and uses the element's natural order. All entries can be retained while the next job changes. Another trap: remove(Object) and contains(Object) use equality, not comparator ordering or the requested record ID. Removing one record can remove a different equals-equal record, and duplicate occurrences need separate counting.

This workbench compares bounded old and candidate operations on fixed synthetic records; it checks real JVM behavior against a model, enumerates only supplied alternatives, and finds minimum edits preserving explicitly selected evidence. HeapBoundaryReceipt addresses Python heapq top-k replacement/admission, ComparatorChainReceipt stable Java List.sort, DequeEndReceipt FIFO/stack and null policies, and RecursiveQueueReceipt SQLite traversal. Here the distinct subject is Java PriorityQueue constructor runtime type, comparator retention, equality deletion, and queue head identity with multiplicities.

## Run offline

Linux, Python 3 standard library and already installed OpenJDK **21.0.13.1** source-file launcher/compiler (tested CPython 3.12.16). No downloads, external data, network, extra modules, paid API or service. Unsupported runtime or model/native mismatch is HOLD. Unpack to a new folder; use fresh output paths:

    python3 -B priority_queue_head.py plan examples/01-collection-runtime-type-keeps-comparator.json --out receipt.json --export replay
    python3 -B priority_queue_head.py check examples/01-collection-runtime-type-keeps-comparator.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir replay-check

Example 01 has equal copied membership but the ArrayList route changes head from ID 4 to 0. The repair restores the Collection overload receiving the actual PriorityQueue. Examples 09/14–19 show equals-based removal, duplicates and ambiguity. walkthrough/ includes an actual verified proposal with exact final state bytes. Exit 0 = match/repair (check and replay: expected observations matched, including modeled API exceptions); 2 invalid input/output/receipt; 3 HOLD (no certified export). Check recomputes equality, not a signature.

## Fixed catalogue and bounded contract

All records are immutable synthetic IDs, no real jobs or arbitrary comparators/callbacks.

| ID | priority | equals-group |
|---:|---:|---:|
| 0 | 2 | 0 |
| 1 | 0 | 1 |
| 2 | 0 | 2 |
| 3 | 1 | 0 |
| 4 | -1 | 2 |
| 5 | 2 | 1 |

Natural Comparable order is ID ascending. Comparator modes 0 natural, 1 ascending priority then ID, 2 descending priority then ascending ID, 3 ascending priority alone (distinct identity ties). The test record's equals intentionally groups IDs by equals-group, independently from priority; hashCode follows equals-group. Never interpret group equality as object identity.

Contract version 1, steps 1–8, fixtures 1–4. Each fixture has mode and ids (0–5 tokens, up to five initially, duplicates allowed). Each step selects old and choices (1–5 distinct alternatives; choice index 0 is candidate). Ops contain op and args. Queue target 0 current or 1 saved. Initially only current exists. Token 99 represents null for operation argument, never an inserted member.

| op | args | fixed behavior |
|---|---|---|
| copy / rebuild | [route] | Copy current to independent saved / replace current with new queue |
| swap / drop / restart / noop | [] | Swap queues; discard saved; reset from fixture; no-op |
| offer / add | [queue,id] | Actual insertion; null rejected |
| peek / element / poll / remove_head | [queue] | Inspect/remove head, with null or exception on empty |
| contains_eq / remove_eq | [queue,id] | Actual contains(Object)/remove(Object), equals-group matching, one occurrence for removal |
| contains_id / remove_id | [queue,id] | Fixed predicate (stream anyMatch / removeIf), ID match, all occurrences for removal |
| clear | [queue] | Clear target queue |

Routes: 0 PriorityQueue(PriorityQueue), 1 PriorityQueue(Collection) with actual PriorityQueue, 2 PriorityQueue(Collection) with new ArrayList(current), 3–6 new PriorityQueue(comparator mode route-3) then addAll(current). Both queues are independent; only immutable synthetic item references may be shared. Sorting/grouping only for canonical evidence; iterator/internal heap order is never treated as priority order.

**Ambiguity guard:** If distinct IDs tie for the least comparator rank, a requested peek/element/poll/remove_head is withheld (scope_hold, ready=false). Multiple occurrences of the same ID do not create a distinct-ID ambiguity. If remove_eq could choose among different equals-equal IDs, the removal is withheld, even if the requested ID is present. Missing saved queue likewise HOLD. Later stages blocked, even restart. These are conservative tool guards, not Java exceptions; Java specifies arbitrary tie selection and one matching equals removal. No selected operation that returns an arbitrary identity or mutates one arbitrary matching ID is used. For diagnostic evidence only, actual queue.peek is checked against the minimal comparator class and a separate copy is drained; each tie group is canonicalized by ID with multiplicity, so the particular tied identity selected on this build is never exported as a certified priority order. Use current/saved_head_candidates to inspect ambiguity; head=null means empty or multiple distinct candidates (distinguished by candidate list). Actual expected API exceptions may be verified; lock status and result if success matters.

## Receipt and minimum search

Views specify id, fixture, stage (0 initial), metric, target old/candidate/soft (at least one hard). Metrics: status, result, operation_value, current/saved_mode, current/saved_ids, current/saved_head, current/saved_head_candidates, current/saved_drain_groups, current/saved_eq_ambiguous, current/saved_group_counts, requested_group_matches, requested_id_matches, requested_priority_matches (comparator-equal rank, not raw priority), copy_comparator_preserved, copy_membership_preserved, copy_head_changed, current/saved_delta ([ID,before count,after count]), operation_withheld, state (full observation), others in priority_native.py KEYS. Compare comparator mode separately even if this fixture has the same head. Copy route is a policy and evidence records the actual comparator, not the constructor overload's name.

Minimization: number of edited steps, number of views changed from the original candidate (including soft), then lexicographic indices. Complete the first feasible depth; cap default 10,000 (1–10,000), 6 MB JSON byte limit, 60 views. Guarded old reference -> hold_reference_invalid, guarded candidate not feasible; same-depth native discrepancy, incomplete minimum proof, no feasible solution, unsupported runtime -> HOLD. Export includes fixed Java probe, standalone Python replay, recipe, full trace, observation ledger, and .final files containing canonical JSON state [current,saved] + LF, not serialized Java data. No automatic source edits.

## Primary sources and limitations

Oracle JDK 21 [PriorityQueue](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/PriorityQueue.html), [Queue](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Queue.html) and [Collection](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collection.html). Public ordering and constructor/equality contracts checked by actual JVM; tie choice deliberately unclaimed. No application scheduling, time, concurrency, capacity/performance, mutable priority records, comparator supplied by user, arbitrary Java, network, or general safety guarantees. MIT with inherited notices; see LICENSE, Japanese README.ja.md and VALIDATION.md.
