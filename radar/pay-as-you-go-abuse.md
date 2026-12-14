# Pay-as-you-go abuse evaluation

Learn how to identify subscription customers at risk of service abuse by not paying their next invoice.

The Radar API provides a pay-as-you-go abuse signal that can help you identify subscription customers who are likely to abuse the platform by intentionally not paying their next invoice. Use this signal for post-paid billing models where customers accumulate usage before being charged. For example, use it for usage-based services that bill at the end of the month.

Use this signal to manually review high-risk accounts, issue an early invoice, or limit product access before a billing cycle ends.

## How it works

To receive a non-payment abuse risk signal, simulate a future invoice payment instead of evaluating a payment at checkout. The risk signal indicates whether the customer’s upcoming invoice is at risk of abuse.

A diagram showing the non-payment abuse evaluation flow for a subscription. (See full diagram at https://docs.stripe.com/radar/pay-as-you-go-abuse)

```text
[Your server] -- POST billing_evaluations (simulated invoice) --> [Stripe API]
[Stripe API] -- signals.non_payment_abuse.risk_level --> [Your server]
[Your server] -- Take action (review, limit usage, or issue an early invoice) --> [Your server]
```

Use the [Create a Billing Evaluation](https://docs.stripe.com/api/radar/billing-evaluation/create.md?api-version=preview) endpoint to evaluate subscriptions outside of a checkout flow, such as from a background worker during a billing cycle.

### When to evaluate a customer 

Non-payment abuse risk changes throughout a customer’s billing lifecycle. The signal becomes more accurate as you learn more about the invoice amount and payment method. You can predict non-payment at three points in the lifecycle, each requiring a different control.

The subscription billing lifecycle, from saving a customer's card to paying an invoice. The diagram shows three points for predicting non-payment: Case 1 during the first billing cycle, Case 2 when usage accrues mid-cycle, and Case 3 during the next billing cycle. (See full diagram at https://docs.stripe.com/radar/pay-as-you-go-abuse)

```text
[User saves card] --> [Subscription created]
[Subscription created] --> [Usage accrues]
[Usage accrues] --> [Invoice created]
[Invoice created] --> [PaymentIntent created]
[PaymentIntent created] --> [Payment succeeds]
[PaymentIntent created] --> [Payment fails]
[Payment succeeds] --> [Next billing cycle]
[Next billing cycle] --> [Usage accrues]
[Case 3: Subsequent cycles]
[Case 1: First billing cycle]
[Case 2: Mid-cycle]
```

| Billing stage | When to evaluate | Risk signal | Recommended action |
| --- | --- | --- | --- |
| Case 1: First billing cycle | When a customer signs up and saves a payment method, such as when you confirm a [SetupIntent](https://docs.stripe.com/api/setup_intents.md) or create a subscription | Non-payment abuse isn’t available at this stage because no usage has accrued and there’s no invoice amount to evaluate. Instead, use [free trial abuse prevention](https://docs.stripe.com/radar/free-trial-abuse.md), which evaluates the customer when they save a payment method. | Block the payment method setup if the risk is high. |
| Case 2: Mid-cycle | During the billing cycle, as usage accrues | Non-payment abuse, with the actual or estimated amount accrued so far passed as `payment_details.amount`. | Issue an early invoice, request a prepayment, or pause the service. |
| Case 3: Subsequent cycles | Before each recurring invoice finalizes, and again as usage accrues mid-cycle | Non-payment abuse, with the upcoming invoice amount passed as `payment_details.amount`. | Flag the renewal for manual review or require a credit top-up before allowing usage to continue. |

The signal is most accurate when `payment_details.amount` is close to the final invoice amount. Instead of evaluating risk only at the beginning of a billing cycle, re-evaluate it as usage accrues and pass the latest projected amount each time.

## Create a billing evaluation 

To request a non-payment abuse risk level, provide a tokenized card payment method, customer reference or inline customer attributes, and an expected invoice amount.

Identify the customer using exactly one of the following fields:

- `customer_details.customer`: Pass a Customer ID.
- `customer_details.customer_account`: Pass the ID of a customer-configured [Account](https://docs.stripe.com/api/v2/core/accounts/object.md#v2_account_object-configuration-customer).
- `customer_details.data`: Pass the customer’s attributes inline if the customer isn’t represented by a [Customer](https://docs.stripe.com/api/customers/object.md) or an Account.

These fields are mutually exclusive, and every request must include one of them.

An email address is also required. If you pass `customer_details.data`, include `data.email`. If you reference a Customer or an Account, the referenced object must have an email address. Otherwise, the request returns a `400` error.

#### Customers v1

```curl
curl https://api.stripe.com/v1/radar/billing_evaluations \
  -u "<<YOUR_SECRET_KEY>>:" \
  -H "Stripe-Version: 2026-11-18.preview" \
  -d "payment_details[amount]=2500" \
  -d "payment_details[currency]=usd" \
  -d "payment_details[payment_method_details][payment_method]={{PAYMENT_METHOD_ID}}" \
  -d "customer_details[customer]={{CUSTOMER_ID}}"
```

#### Accounts v2

```curl
curl https://api.stripe.com/v1/radar/billing_evaluations \
  -u "<<YOUR_SECRET_KEY>>:" \
  -H "Stripe-Version: 2026-11-18.preview" \
  -d "payment_details[amount]=2500" \
  -d "payment_details[currency]=usd" \
  -d "payment_details[payment_method_details][payment_method]={{PAYMENT_METHOD_ID}}" \
  -d "customer_details[customer_account]={{CUSTOMER_ACCOUNT_ID}}"
```

Stripe returns a `signals.non_payment_abuse` object in the response:

```json
{
  "id": "beval_***",
  "object": "radar.billing_evaluation",
  "created_at": 1704067200,
  "livemode": true,
  "metadata": {},
  "signals": {
    "non_payment_abuse": {
      "evaluated_at": 1704067200,
      "risk_level": "normal"
    }
  }
}
```

The response includes only the `non_payment_abuse` signal. Use `signals.non_payment_abuse.risk_level` in your evaluation logic.

### Retrieve payment details from a subscription

To evaluate a Stripe Billing subscription, retrieve the required inputs from the subscription and its upcoming invoice.

First, retrieve the payment method and customer from the subscription:

```curl
curl -G https://api.stripe.com/v1/subscriptions/{{SUBSCRIPTION_ID}} \
  -u "<<YOUR_SECRET_KEY>>:" \
  -d "expand[]=customer"
```

Get the invoice amount:

```curl
curl https://api.stripe.com/v1/invoices/create_preview \
  -u "<<YOUR_SECRET_KEY>>:" \
  -d "customer={{CUSTOMER_ID}}" \
  -d "subscription={{SUBSCRIPTION_ID}}"
```

Use the subscription’s `default_payment_method`, or the customer’s `invoice_settings.default_payment_method`), and `amount_due` from the upcoming invoice.

## Risk levels 

| Value | Description |
| --- | --- |
| `normal` | This level is low risk. No action is required. |
| `elevated` | This level is moderate risk. Consider manual review or usage limits. |
| `highest` | This level is high risk. Consider pausing usage or requiring prepayment. |
| `low` | This level is low risk. No action is required. |
| `not_assessed` | This signal wasn’t assessed. |
| `unknown` | The risk level is unknown. |

## Sandbox behavior

In a sandbox, the following test cards return a predefined `signals.non_payment_abuse.risk_level`. Pass a test `PaymentMethod` ID in `payment_details.payment_method_details.payment_method`, or create a `PaymentMethod` using one of the card numbers and pass the resulting `pm_...` ID.

#### PaymentMethods

| PaymentMethod | Risk level |
| --- | --- |
| `pm_card_radarBlock` | `highest` |
| `pm_card_riskLevelHighest` | `highest` |
| `pm_card_riskLevelElevated` | `elevated` |

#### Card numbers

| Card number | Risk level |
| --- | --- |
| 4100000000000019 | `highest` |
| 4000000000004954 | `highest` |
| 4000000000009235 | `elevated` |

All other test cards, including those listed on the [fraud prevention testing](https://docs.stripe.com/testing.md?testing-method=payment-methods#fraud-prevention) page, return a `risk_level` of `not_assessed`.

## API behavior

This endpoint fails open. A `4xx` or `5xx` response from Stripe doesn’t affect your subscription or billing flow. You can retry the request or proceed without the risk signal.
