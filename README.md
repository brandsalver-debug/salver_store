# SALVER Store Demo

A mobile-first Persian RTL menswear storefront prototype built with Next.js.

## Run locally

1. Install Node.js 20+ on a computer.
2. Run `npm install`
3. Run `npm run dev`
4. Open `http://localhost:3000`

## Important payment status
This project is a visual/storefront prototype only. The checkout button intentionally does NOT charge a card. Do not collect or store card details.

Before enabling real payments:
- The store owner must obtain and approve a merchant account/gateway contract.
- Confirm the current official gateway API version and callback/verification contract with the provider.
- Implement payment creation and server-side verification in server routes.
- Store API secrets only as server environment variables (never in browser code or GitHub).
- Persist orders and payment states in a database; mark an order paid only after the gateway's server-side verification succeeds and the verified amount/invoice match.
- Test cancellations, duplicate callbacks, failed payments, amount mismatch, and replay attempts.

The legacy public Sepal documentation currently warns that it is outdated, so this starter deliberately does not hard-code its legacy endpoints. Confirm the current API with Sepal before integrating.
