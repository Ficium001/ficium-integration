# Changelog

## 1.21.0 — 2026-12-29

A borrower can choose which institutions see a request: their employer's, or one they already bank with, can be left out.

- `request.published`: optional `excluded_institutions`. The receiver enforces it everywhere (lists, alerts, automatic
  offers, APIs) and tells nobody. Always the full list; the borrower can let one in later, never take one out.
- Event `market.institutions` (institution → borrower): the institutions that take requests, by country and product.
  Full state for that sender.
- A sender that delivers to one institution's own API sends it nothing when it is left out, and never the list.
- **Order: the borrower app upgrades before the institution app sends `market.institutions`; the institution app
  upgrades before a borrower may leave anyone out. An older one ignores the list and shows the request to everybody.**

## 1.20.0 — 2026-12-28

Two people can ask together, and the institution knows it. A joint request looked like one person's, on one income.

- `request.published`: optional `co_applicants` (role, liability, an anonymous profile), and `joint`, the figures of the
  borrower and the co-applicants together. `phase1` stays the borrower's own. A joint request is sent only once
  everyone on it has agreed.
- `joint.net_worth` is handled like `phase1.net_worth`: placed in the institution's own ranges, never shown.
- `acceptance.request`: optional `co_applicants`, the details each of them agreed to give the institution whose offer
  is accepted. Unknown fields are refused, as for the borrower.
- **Order: the institution app upgrades first.** An older one ignores `co_applicants` in a request, and refuses an
  acceptance that has it.

## 1.19.0 — 2026-12-28

A request says which country it is for. It was guessed from the currency, so where several countries share one (the
CFA franc, the euro) it could be filed under the wrong country.

- `request.published`: optional `country` (ISO 3166-1 alpha-2): where the product is wanted, which is not always where
  the borrower lives. Senders deliver the request only to institutions of that country.
- Absent: the receiver works it out from the home currency as before, and must refuse when more than one country uses it.
- **Order: the institution app upgrades first.** An older one ignores `country` and goes on guessing.

## 1.18.0 — 2026-12-27

Each institution sets its own net worth ranges. The borrower app no longer decides where they start.

- `request.published` phase 1: optional `net_worth`, a figure in the home currency. The receiver places it in the
  institution's own ranges and keeps the figure to itself. No screen, rule result, webhook or API may carry it.
- `net_worth_band` stays valid for requests already sent. New ones carry `net_worth` instead.
- **Order: the institution app upgrades first.** An older one ignores `net_worth`, so its banks see no net worth.

## 1.17.0 — 2026-12-27

A borrower paid in another currency can borrow in it, and the institution sees which currency the pay is in.

- `request.published` phase 1: optional `income_currency`, and `income_amount` when it is not the home currency.
  `gross_monthly_income` stays in the home currency, so everything worked out from it is unchanged.
- Older receivers ignore both. The institution app upgrades first, or the institution doesn't see them.

## 1.16.0 — 2026-12-27

A borrower can ask in a currency other than their market's, e.g. a deposit in USD in Mauritius.

- `request.published`: optional `home_currency` and `home_rate` (value of one unit of `currency` in `home_currency`
  on the day of posting). `amount` stays in `currency`. Limits and income are in the home currency, so a receiver
  compares `amount * home_rate` with them. Absent means the request is in the home currency, today's behaviour.
- **Order: the institution app upgrades before the borrower app sends a request in another currency.**

## 1.15.0 — 2026-12-25

After a borrower accepts, the institution says yes or no by a date, and both sides know what happens next.

- `acceptance.response`: `pipeline_id` can be null, for an institution that doesn't run its deals on Ficium. Before,
  its acceptances failed validation and were rolled back. Optional `answer_due_at`.
- Event `acceptance.answered` (institution → borrower): `confirmed`, or `declined` with one of five reasons. Never free text.
- Event `acceptance.client_update` (borrower → institution): the borrower changed their mind, did not sign, or says
  whether the money arrived.
- `request.published` phase 1: optional `income_basis` (`told`, `payslip_provided`, `checked`) and `dsr_example_rate`.
  `income_verified` means the income was checked, as documented. It was filled from the identity check.
- **Order: the borrower app upgrades before the institution app sends a null `pipeline_id` or `acceptance.answered`;
  the institution app upgrades before the borrower app sends `acceptance.client_update`.**

## 1.14.0 — 2026-12-23

Each institution sets how soon it contacts a borrower who accepted its offer.

- `acceptance.response`: optional `institution.contact_within_business_days` (1 to 30, or null). Null or absent means
  no time is promised, and the borrower app must not state one. Older receivers ignore it.

## 1.13.0 — 2026-12-22

Ficium's admins decide, per item, when institutions see who a client is.

- `request.published`: optional `client_details` (`full_name`, `phone`, `email`, `address`, `date_of_birth`,
  `document_number`): the items visible from posting, each agreed to by the borrower. Absent means anonymous,
  today's behaviour. Older receivers ignore it.
- `request.identity_disclosed`: `disclosed_identity` may be any subset, so `full_name` is no longer required.
  **Receivers upgrade before an admin hides the name at this stage.**

## 1.12.0 — 2026-12-22

Chat messages people can read, and only the ones that fit the product.

- `a.conditions_note`: the five conditions now read as sentences ("your salary must be paid into an account with us")
  instead of codes (`salary_domiciliation`). `params` still carry the code. An enum param's wording is its `labels`.
- `chat_body_matches` (Python) / `chatBodyMatches` (TypeScript): what a receiver calls to check a structured
  `chat.message`. It also accepts the old wording, so **receivers upgrade first, then senders**.
- Every template has `applies_to` (`borrow`, `save`, `invest`). `chat_templates(side, product_type)` /
  `chatTemplates(side, productType)` return only the ones that fit, so a saver is no longer asked about early
  repayment. New catalog `product-groups.v1.json` and `product_group()` / `productGroup()`.
- No event or schema change.

## 1.11.0 — 2026-12-16

Banks choose whether to bid with their name. The rule is reciprocal: a bank that hides its name sees an anonymous
borrower; a bank that shows its name can see the borrower, but only if the borrower agreed.

- `bid.placed` / `bid.updated`: optional `institution_disclosure` (`named` | `anonymous`; absent = `named`, today's
  behaviour). An anonymous bid must carry `institution_name` "Anonymous institution" and no logo (schema-enforced).
- `request.published`: optional `named_bidder_consent` (absent = false).
- Event `request.identity_disclosed` (borrower → institution): the borrower's identity for ONE institution that placed a
  named bid on a request whose borrower consented. Same fields as the acceptance call's `released_identity`.
- New event type: receivers ship support before senders emit it.

## 1.10.0 — 2026-10-18

The last direct links between the borrower app and the portal move into the contract.

- Event `request.window_closed` (institution → borrower): a request's bidding window closed, with `offers` /
  `no_offers` and the offer count. Replaces the institution database calling the borrower app over HTTP with a
  shared secret.
- `market.intelligence` is now fully specified (it had open items and no emitter): rates as decimal fractions,
  explicit fields, no institution identity. Replaces the borrower app fetching it from the portal with a shared secret.
- New event type: receivers ship support before senders emit it.

## 1.9.1 — 2026-10-18

- Fix: the repo consistency check required a schema `$id` on the chat template catalog, which is data, not a schema;
  it now checks catalogs for their own shape. v1.9.0 was tagged with that check red: use 1.9.1. No contract change.

## 1.9.0 — 2026-10-18

Chat between borrowers and institutions through the contract only (it used to be read and written in the borrower
database by the portal).

- `schemas/catalogs/chat-templates.v1.json`: the 19 structured message templates, shared by both sides (data, not a
  schema; both loaders skip `catalogs/`).
- `render_chat_message` (Python) / `renderChatMessage` (TypeScript): validate params (typed, bounded, unknown params
  dropped, every placeholder filled) and render. Same algorithm, same fixtures (`fixtures/chat/render`). Decimals render
  with up to 4 places and no trailing zeros, so `2` is `2` on both sides (Python used to print `2.0`).
- `chat.message`: a receiver re-renders a structured message and rejects a body that differs; free text only for the
  accepted institution; never a person's identity.

## 1.8.0 — 2026-10-17

- Event `request.declined` (institution → borrower): one institution declined to make an offer. Only that
  institution stops seeing the request; it stays open to every other institution. Anonymous (no institution
  identity). Replaces the portal writing into the borrower database, which also closed the borrower's request
  and cancelled it for every institution on the first decline.
- New event type: receivers ship support before senders emit it.

## 1.7.0 — 2026-10-17

No direct links between the borrower app and the portal: the loan tracker now runs on events.

- Event `deal.progress_updated` (institution → borrower): a deal's full progress (status, agreed terms,
  borrower-visible stages with their borrower-facing labels and dates), sent whenever it changes. Full state, so
  a missed or reordered event can't leave the borrower side wrong. Replaces the tracker's direct call to the
  portal, which sent the borrower's account id.
- `pipeline.stage_advanced` is deprecated: never emitted, and a per-stage delta can't rebuild the tracker. It
  stays valid in v1 and will be removed in v2.
- New event type: receivers ship support before senders emit it.

## 1.6.0 — 2026-10-17

Architecture rule: everything between the borrower side and the institution side goes through the interface
API. No direct calls, database connections or storage access between them.

- `document_upload.response.upload_url` is now an interface endpoint,
  `PUT /integration/v1/deal-documents/uploads/{upload_id}/content`, never a storage URL. The borrower side PUTs
  the raw bytes there, signed over the bytes with the same scheme and keys as the calls. Enforced by pattern.
- `document_complete`: the institution checks the hash against the bytes it received on that endpoint.
- Nothing implemented the 1.5.0 storage-URL behaviour yet, so no deployed side breaks.

## 1.5.0 — 2026-10-17

Reusing documents the borrower already holds. When a bank requests a document, the borrower either shares a
matching copy from their vault or uploads a new one.

- Checklist item (`deal_document`): optional `document_type` (aligned with the vault's types) and
  `max_age_days`. Age is measured from the document's own date (payslip period, statement date). A copy older
  than `max_age_days`, or whose date is unknown, must be uploaded new.
- `document_upload.request`: required `source` (`vault` or `new`); `document_date` is required for a vault copy
  so the institution can check its age too.
- Nothing implements 1.4.0 yet, so tightening the upload call here breaks no one.

## 1.4.0 — 2026-10-17

Phase 2: borrowers upload a deal's documents themselves. Only for deals they accepted; files never pass
through either API.

- Event `deal.documents_updated` (institution → borrower): the deal's full checklist (what's needed, from
  whom, status, review note), sent whenever it changes. No file names or contents.
- Call `POST /integration/v1/deal-documents/uploads`: borrower asks for a one-time upload slot for one checklist
  item (PDF, JPEG or PNG, at most 10 MB); returns an https `upload_url` and its expiry.
- Call `POST /integration/v1/deal-documents/uploads/{upload_id}/complete`: borrower confirms with the file's
  SHA-256; returns the item's new state.
- New event type: receivers ship support before senders emit it (the borrower app upgrades first).
- Fix: the TypeScript `VERSION` constant said 1.2.0 in 1.3.0; the consistency check now covers it.

## 1.3.0 — 2026-10-17

- `bid.placed`, `bid.updated`: a benefit may carry its value, so the borrower side can price it. Optional
  `value_amount` with `value_unit`, always together:
  - `rate_pa`: reduction of the yearly rate as a decimal fraction, like every rate here (0.25% off is `0.0025`).
    Values above `0.1` are rejected as a unit error.
  - `fee_fraction`: share of a fee waived, `0` to `1`.
  - `amount`: money in the bid's currency.
- The benefit item is now one shared definition (`common.v1.json#/$defs/benefit`) used by both events.
- Additive: every 1.2.0 event stays valid, and receivers on 1.2.0 ignore the new fields.

## 1.2.0 — 2026-10-02

- `request.published`: an allocation line's `amount` may be `null` (and is no longer required). Found by the contract gate on the first
  real backfill: 2 of 13 live requests have allocation lines with no amount because the borrower lets institutions decide the split.
  A line still needs a `product_type`. Loosening only; every v1.1.0 event stays valid.

## 1.1.0 — 2026-10-02

- `request.published`: the employer name is no longer part of Phase 1. It is removed from the allowed
  properties and `employer` is added to the rejected identifiers. In a market the size of Mauritius the employer
  alone can identify a borrower. This tightens validation, but no producer existed yet, so no sender is affected.

## 1.0.0 — 2026-10-01

- Envelope v1 with per-type routing and source rules.
- Nine event types: `ping`, `request.published`, `request.status_changed`, `chat.message`, `bid.placed`, `bid.updated`, `bid.withdrawn`, `pipeline.stage_advanced`, `market.intelligence`.
- Acceptance call request and response schemas.
- Python and TypeScript validators and HMAC-SHA256 signing, tested against shared fixtures and signing vectors.
