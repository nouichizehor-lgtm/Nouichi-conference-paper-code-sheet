# Expert-Modeling Ladder: coding sheet and reporting checklist

Companion material for "The Sim-to-Real Gap in Human-AI Deferral: How Expert Behavior Is Modeled in Healthcare Decision Systems".

Files: `coding_sheet.csv` (study-level coding of the 18 examined Tier A records).

Column `method_type`: *deferral* (routes or defers cases to a human), *fusion* (combines human and AI predictions without routing cases), *human-AI experiment*, or *implementation study*.

## The Expert-Modeling Ladder (Section IV)

A study is placed by the most realistic expert used in its evaluation. A study may use several levels; record both the levels used and the highest one.

| Level | Expert in the evaluation | What it can show | What it cannot show |
|---|---|---|---|
| L0 | Oracle: abstained cases are assumed to be answered correctly | Selective accuracy of the model | Anything about real expert errors or workload |
| L1 | Synthetic expert: a noise or accuracy function, possibly with a fatigue or cost model | Algorithmic properties, controlled stress tests | Whether real experts behave like the function |
| L2 | Real expert labels collected offline, before and independent of the AI | Real error patterns and heterogeneity | How experts react when they see the AI or the deferral |
| L3 | Interactive study: real participants use the system | Over-reliance, anchoring, belief updating | Long-term workflow effects |
| L4 | Prospective or deployed system | Workflow, outcomes, adoption | --- |

The jump from L2 to L3 is the critical step. At L2 the expert's answer is a fixed recorded label produced without the AI. In a deployed system the expert sees a case because the AI deferred it, and may also see the AI's output.

Status: a level is *confirmed* when the text states the expert source and *probable* when it is implied (for example by the datasets used).

## Ten-item reporting checklist (Section VI)

1. **Ladder level:** the highest level reached, and every level used.
2. **Expert source:** for synthetic experts, the generating function and its parameters; for real experts, number, qualifications and collection protocol.
3. **Heterogeneity:** the number of experts and per-expert performance, not only the average.
4. **Ground truth:** how it was defined relative to expert labels (adjudicated panel, biopsy, follow-up) to avoid circularity.
5. **Human factors:** which of fatigue, workload cap, deferral cost, availability and expert drift are modeled, and which are ignored.
6. **Interaction:** whether the expert sees the AI output, and how anchoring or over-reliance was considered.
7. **Paired results:** results on synthetic and real experts side by side whenever both are available.
8. **Cost accounting:** the deferral cost and the share of cases deferred (coverage).
9. **Data release:** whether the expert labels are available.
10. **Novelty claims:** any "first" claim must define its terms and cite the search that supports it.
