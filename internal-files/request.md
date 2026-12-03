# Request — SheetSync

Planning record for the studio seed. This is the job a client would submit. No Nestlancer client account is attached yet.

- Repo name: `link-sheetsync`
- Source pack: `nestlancer-documentation/projects/29-sheetsync`
- Request category: `ecommerce`
- Intended buyer: Shopify Store Owner

## Title
SheetSync - Shopify to Sheets Realtime

## What was asked
Ops team copy-pastes orders to sheets. The original business claims are supplied assumptions, not independently validated market statistics.

## Build concept
Every new Shopify order auto-pushed to Google Sheets + Telegram alert.

## Requirements
- **F1:** Receive signed new-order Shopify webhook.
- **F2:** Map agreed order fields into one Google Sheet.
- **F3:** Send one Telegram notification.
- **F4:** Retry transient failures with event deduplication.

## Budget the request would carry
- Proposed: ₹25,500
- Same amount in paise for `POST /requests`: 2550000
- Currency: INR
- Flexible: no, until a client negotiates
- Deadline: not set

## Still open before seed
- Nestlancer client account (name, email, company)
- Preferred start date and deadline
- Whether budget min/max should differ from the proposed total
