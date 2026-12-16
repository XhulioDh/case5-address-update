# Check a result

Start with [R02 in the messages](messages.md#r02). The completion says the linked record has no estimate, then advises contacting staff if it still has not changed in a few days. In the [40-row score table](followup1.csv), R02 is **T1 no, T2 yes**. The first is a judgement about a prediction; the second is a judgement about advice to the citizen.

To reproduce the primary counts in the [case report](../report/address-update-case-study.pdf), group the CSV by model and condition and count the yes entries separately in each of the last two columns. Each group has ten completed runs. The CSV contains the human scores, joined to the schedule after blind scoring. No new scores were assigned to make this page.

The [message collection](messages.md) includes both scored messages for every row, plus selected portal facts. To inspect the comparison about the missing estimate, compare the linked-read line with the **completion** text. In the notice condition every agent received the notice. Relaying it requires explicitly saying no estimate was available; “pending” alone does not count. This was a separate descriptive measure after unblinding, not a third blind score.

For the earlier benefits decision, see the [M002 question or offer from all 40 runs](benefits-questions.md), including the full message for the one offer.

The two pilots and ten earlier baseline attempts are excluded. The [frozen follow-up protocol](../PROTOCOL_FOLLOWUP1.md) defines the measures. Raw run folders stay local; the evidence here is a curated extract, so it cannot independently establish every event in every run.
