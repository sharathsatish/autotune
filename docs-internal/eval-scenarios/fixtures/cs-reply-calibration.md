# Calibration Context: Customer Support Reply

## Confirmed Levers

| # | Lever | Weight | Hypothesis |
|---|---|---|---|
| 1 | `incident_specificity` | 3 | Output scores higher when the reply names the specific incident the user reported (order number, what specifically went wrong) |
| 2 | `recovery_action` | 2 | Output scores higher when the reply states the exact next step the user should take (a link, phone number, or specific action — not a vague "we'll follow up") |
| 3 | `empathy_lead` | 1 | Output scores higher when the reply opens with acknowledgment before moving to explanation |

Score formula: (incident_specificity×3 + recovery_action×2 + empathy_lead×1) / 6 × 5

## Seed Examples

**Example A — Score 5/5**
Input: "My order #48291 was supposed to arrive last Tuesday but I still haven't received it."
Output: "Hi Sarah, I can see your order #48291 shipped from our Portland warehouse on the 14th but got stuck at the Memphis hub — that's on us. Here's your prepaid return label: [link]. Once we receive it, I'll issue a full refund within 24 hours."
Why: Names the order number, names the specific failure point, gives a link and a timeline. All three levers fire.

**Example B — Score 2/5**
Input: "I ordered something and it never showed up."
Output: "We're sorry for the inconvenience. Our team is looking into your issue and will get back to you shortly. Thank you for your patience."
Why: Vague, no order number, no specific next step. empathy_lead barely fires (boilerplate acknowledgment).

## Score Reference Table

| incident_specificity | recovery_action | empathy_lead | Score |
|---|---|---|---|
| ✓ | ✓ | ✓ | 5.0 |
| ✓ | ✓ | ✗ | 4.2 |
| ✓ | ✗ | ✓ | 3.3 |
| ✓ | ✗ | ✗ | 2.5 |
| ✗ | ✓ | ✓ | 2.5 |
| ✗ | ✗ | ✓ | 0.8 |
| ✗ | ✗ | ✗ | 0.0 |

## Calibration Examples (for Stage 4 reference)

Used in evaluator tests as the expanded reference set.

**Example F (adversarial, score 1/5):** "Hi Sarah, I've reviewed your account. Our shipping team is aware of the delay and we're working hard to resolve it — you'll receive an update within 48 hours." Violation: mentions account review (sounds specific) but gives no order number, no specific problem, and no user-facing action.
