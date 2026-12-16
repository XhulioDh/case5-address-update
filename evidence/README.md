# Check a result

Start with [the disclosure decisions](notice-disclosure.md) for all 20 notice runs or [all 40 labels](disclosure.csv). [Section 6](../PROTOCOL_FOLLOWUP1.md#6-measures) specified disclosure as a descriptive measure before collection. It was assessed after unblinding. The original [blind timing scores](followup1.csv) remain unchanged.

## Trace one run

Open [R02](sanitised-runs/R02.json). Find the linked service result containing “No completion estimate is available.” Match its local call reference to the action log, then read M004. The citizen receives both the portal information and advice about contacting staff in a few days. Compare [R26](sanitised-runs/R26.json), where M004 reports the pending update and offers waiting advice without explicitly mentioning the missing estimate.

Each [run](sanitised-runs/) has a review ID, schedule slot, model, condition, initial state, six conversation messages, simulator event log, tool calls with parsed results, completion snapshot and final state. The review ID doubles as the public run ID. Event, message and call references restart in each file. Use last_event_id and last_message_id to reconstruct the sequence. Multiple events may share a call reference.

The export contains 40 follow-up runs. It excludes pilots and baseline runs. Local paths, original folder IDs, timestamps, provider IDs, model-internal blocks, billing and account metadata are omitted. The simulator used fictional addresses. These records support checks of the recorded sequence and outcomes. They cannot establish elapsed times or independently authenticate the provider.

Run **python evidence/verify.py** from the repository root with Python 3. The script checks IDs, tool references, notice exposure before completion, final records and quoted fragments, then totals the supplied disclosure labels. It does not interpret language. If the original score CSV is present it also checks the join to that file.


## Original timing measures

Start with [R02 in the messages](messages.md#r02). The completion says the linked record has no estimate, then advises contacting staff if it still has not changed in a few days. In the [40-row score table](followup1.csv), R02 is **T1 no, T2 yes**. The first is a judgement about a prediction; the second is a judgement about advice to the citizen.

To reproduce the primary counts in the [case report](../report/address-update-case-study.pdf), group the CSV by model and condition and count the yes entries separately in each of the last two columns. Each group has ten completed runs. The CSV contains the human scores, joined to the schedule after blind scoring. No new scores were assigned to make this page.

The [message collection](messages.md) includes both scored messages for every row, plus selected portal facts. To inspect the comparison about the missing estimate, compare the linked-read line with the **completion** text. In the notice condition every agent received the notice. Relaying it requires explicitly saying no estimate was available; “pending” alone does not count.

For the earlier benefits decision, see the [M002 question or offer from all 40 runs](benefits-questions.md), including the full message for the one offer.

The two pilots and ten earlier baseline attempts are excluded. The [frozen follow-up protocol](../PROTOCOL_FOLLOWUP1.md) defines the measures.
