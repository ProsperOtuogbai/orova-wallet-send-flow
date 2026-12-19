# Crypto Wallet: Send Money Flow

**Type:** Conceptual redesign | **Tool:** Figma | **Role:** UI/UX Designer

▶️ **Clickable prototype:** https://www.figma.com/proto/ExZUgszemKEfKepV3QzPzC/Orova-Wallet---Send-Money-Flow?node-id=0-1&t=VpSHFTKL9cVgnsdq-1

🎨 **Design file (all screens):** https://www.figma.com/design/ExZUgszemKEfKepV3QzPzC/Orova-Wallet---Send-Money-Flow?node-id=0-1&t=lpb524a0cRcGFBxP-1

## The problem
Sending crypto is intimidating for beginners. Wallet addresses are long, fees are confusing, and mistakes are often permanent. This concept explores a send flow that explains each step in plain language and catches errors before money leaves the wallet.

## Who it's for
First-time crypto users who want to send money to someone they know without worrying about making a costly mistake.

## The flow (4 screens)
1. **Send:** enter the amount and the recipient, with a plain-language note on what the recipient will receive.
2. **Review:** a read-only summary of what's being sent, the network fee, and what the recipient gets.
3. **Success:** a receipt-style confirmation with the expected delivery time.
4. **Error (wrong address):** what happens when the address looks incomplete.

## Design decisions
- **No input fields on the review step.** Once users reach the review screen, they check details instead of editing them, which prevents accidental changes right before confirming.
- **Fees explained in plain words.** A short note says the fee goes to the network, not to the app, so the cost doesn't look like a hidden charge.
- **The success screen doubles as a receipt.** Users keep the same summary they confirmed, with a clear delivery time.
- **Error messages say what's wrong and what to do.** The wrong-address screen uses a red outline, a short message ("This address doesn't look right. Check it and try again."), and a disabled button, so the user can't continue until the address is fixed.

## What I'd do next
- Design the low-balance and network-failure error states.
- Add a voice confirmation step, for example confirming the amount and recipient aloud before sending.
- Test the flow with a few first-time crypto users and refine the wording.

## Tools
Figma: frames, auto-layout, components, and a clickable prototype.
