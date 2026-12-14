# Customer abuse prevention

Use Stripe Radar to detect and prevent abuse throughout the customer lifecycle.

Stripe Radar helps you detect customer abuse at signup, login, payment, and throughout a billing cycle. Add checks where you grant access, issue credits, or let customers accumulate usage.

## Assess signups and logins

Before granting access, check for customers creating multiple accounts at signup or sharing accounts at login. Send customer information and a Radar Session to Stripe for a risk assessment. You don’t need to collect a payment method. Use the assessment to decide whether to allow access, require verification, or block the attempt.

[Customer account evaluations](https://docs.stripe.com/radar/customer-account-evaluations.md): Request a risk assessment when a customer signs up or logs in.

[Customer account activity](https://docs.stripe.com/radar/customer-account-activity.md): Send registration and login events without requesting an assessment to build a customer activity history.

## Prevent abuse at trial start and payment 

Use Radar to detect abuse when you collect a payment method or accept a payment. To block high-risk trials or payments, turn on one-click risk controls in the Stripe Dashboard or write custom rules using abuse risk attributes.

[Free trial abuse prevention](https://docs.stripe.com/radar/free-trial-abuse.md): Assess trial starts when customers save a payment method.

[Account farming prevention](https://docs.stripe.com/radar/account-farming.md): Detect coordinated accounts and block associated card payments.

[Bot abuse prevention](https://docs.stripe.com/radar/bot-abuse.md): Detect payments initiated by automated scripts or agents.

[Refund abuse prevention](https://docs.stripe.com/radar/refund-abuse.md): Screen payments for patterns of serial refund abuse.

## Evaluate ongoing customer risk

Reassess risk as customer activity changes and usage grows.

[Customer risk](https://docs.stripe.com/radar/customer-risk.md): Radar updates customer risk assessments as it receives new information. Use the customer risk level in Radar rules to review or block payments. Requires Radar Pro and preview access.

[Pay-as-you-go abuse evaluation](https://docs.stripe.com/radar/pay-as-you-go-abuse.md): Assess non-payment risk as usage grows. Use the result to limit usage, request prepayment, or issue an early invoice.

[Customer labeling](https://docs.stripe.com/radar/customer-labeling.md): Report when you review, restrict, or suspend a customer account. Available in private preview.
