# Customer account evaluations

Get risk evaluations for account registration and login events using the Customer Account Evaluations API.

> #### Availability
> 
> You can use the Account Evaluations API in a sandbox with any Radar plan. To use the API in live mode, you must have Radar Pro or a Radar Pro trial.

The [Account Evaluations API](https://docs.stripe.com/api/v2/signals/account-evaluations.md?api-version=preview) provides risk intelligence for your registration and login flows to detect multi-accounting patterns and suspicious account sharing.

Stripe returns the `user_multi_accounting` and `user_account_sharing` signals synchronously in the evaluation response. Use the results directly in your registration or login flow without waiting for a webhook or polling for completion.

Use these risk estimates alongside your own business rules to decide whether to allow, restrict, or block an attempt. Stripe evaluates customer information and activity, including email addresses and the device, browser, and IP information captured by Radar Sessions. [Report your decision](https://docs.stripe.com/radar/customer-account-evaluations.md#report-outcome) after acting on the result to provide feedback for future evaluations.

- **No payment collection required**: Evaluate risk during registration and at login, before collecting any payment information.
- **Get risk scores earlier**: Apply decision signals earlier in your workflow to get risk scores sooner (login or registration) than you can from a payment. This can help you make informed decisions about allowing or blocking account access where service abuse is suspected.

### Multi-account abuse 

The `user_multi_accounting` signal estimates the likelihood that an end customer is creating multiple accounts to abuse your service.

### Account sharing abuse 

The `user_account_sharing` signal estimates the likelihood that multiple people are sharing a single customer account.

## Account evaluation lifecycle

Represent your customer with either a v1 `Customer` or a v2 `Account` configured as a customer. Both use the Account Evaluations API described in this guide.

1. A customer attempts to register or log in to your application.
2. Capture device information for the attempt and identify the customer account, or use their email address for a registration before creating an account.
3. Request an account evaluation and use the returned risk signals with your business rules to decide whether to allow, restrict, or block the attempt.
4. Report the decision to Stripe to provide feedback on the evaluation.

The following diagram shows the high-level interactions between you (the business), Stripe, and your end customer at registration time.

A diagram showing the Account Evaluations API sequence of interactions for a registration flow. (See full diagram at https://docs.stripe.com/radar/customer-account-evaluations)

```text
[Customer] -- Initiates registration --> [Client app]
[Client app] -- Create Radar Session --> [Stripe API]
[Stripe API] -- Radar Session ID --> [Client app]
[Client app] -- Registration data + radar_session --> [Business back end]
[Business back end] -- Create or retrieve customer account --> [Stripe API]
[Stripe API] -- Customer account --> [Business back end]
[Business back end] -- Request account evaluation --> [Stripe API]
[Stripe API] -- Evaluated signals (score + risk_level) --> [Business back end]
[Business back end] -- Use scores to decide --> [Business back end]
[Business back end] -- Allow/block registration --> [Client app]
[Business back end] -- Report decision --> [Stripe API]
```

## Create a Radar Session

Create a Radar Session on your registration or login page with [Radar.js](https://docs.stripe.com/radar/radar-session.md#radar-js), or use Stripe.js if the page already loads it. For native apps, use the [Stripe iOS or Android SDK](https://docs.stripe.com/radar/radar-session.md#create-radar-session). Follow the [client library setup instructions](https://docs.stripe.com/radar/radar-session.md#setup) for your integration.

> Radar Sessions expire shortly after creation. Create the session as close to submitting the evaluation as possible to avoid a timeout.

## Create an AccountEvaluation

From your server, request an [AccountEvaluation](https://docs.stripe.com/api/v2/signals/account-evaluations/create.md?api-version=preview) to get risk signals from Stripe. Store your API key in an environment variable or secrets manager, and use a restricted key with the required permissions when possible. See [best practices for managing secret keys](https://docs.stripe.com/keys-best-practices.md).

Send the Radar Session ID to your server with the customer’s registration or login information. Pass that ID in the attempt’s `client_details.radar_session` within `account_activity_details.data`. Stripe uses it to associate the captured device information with this attempt, and records the activity in the same call.

[Create a Customer](https://docs.stripe.com/api/customers/create.md) or use an existing one, or [configure a v2 Account as a customer](https://docs.stripe.com/api/v2/core/accounts/create.md#v2_create_accounts-configuration-customer). Use `account_details.customer` for the v1 Customer ID or `account_details.account` for the customer-configured v2 Account ID. Use the same ID for subsequent activity and payments.

To send registration and login events without requesting a risk score, see [Customer account activity](https://docs.stripe.com/radar/customer-account-activity.md).

### Registration flow

Request the `user_multi_accounting` signal to evaluate customer registrations. Reference the customer account you created or retrieved for this attempt.

#### Customers v1

```curl
curl -X POST https://api.stripe.com/v2/signals/account_evaluations \
  -H "Authorization: Bearer <<YOUR_SECRET_KEY>>" \
  -H "Stripe-Version: 2026-11-18.preview" \
  --json '{
    "account_details": {
        "customer": "{{CUSTOMER_ID}}"
    },
    "requested_signals": [
        "user_multi_accounting"
    ],
    "account_activity_details": {
        "data": {
            "type": "registration_attempt",
            "registration_attempt": {
                "client_details": {
                    "radar_session": "rse_****"
                }
            }
        }
    }
  }'
```

#### Accounts v2

```curl
curl -X POST https://api.stripe.com/v2/signals/account_evaluations \
  -H "Authorization: Bearer <<YOUR_SECRET_KEY>>" \
  -H "Stripe-Version: 2026-11-18.preview" \
  --json '{
    "account_details": {
        "account": "{{CUSTOMER_ACCOUNT_ID}}"
    },
    "requested_signals": [
        "user_multi_accounting"
    ],
    "account_activity_details": {
        "data": {
            "type": "registration_attempt",
            "registration_attempt": {
                "client_details": {
                    "radar_session": "rse_****"
                }
            }
        }
    }
  }'
```

The response includes the evaluated signal and an evaluation ID. This registration response excerpt uses an illustrative score.

```json
{
  "id": "acctevl_123",
  "object": "v2.signals.account_evaluation",
  "requested_signals": ["user_multi_accounting"],
  "pending_signals": [],
  "evaluated_signals": {
    "user_multi_accounting": {
      "score": "80.0",
      "risk_level": "highest"
    }
  }
}
```

Save `acctevl_123` from the response’s `id` to [report the decision](https://docs.stripe.com/radar/customer-account-evaluations.md#report-outcome) for this attempt.

### Login flow

Request the `user_account_sharing` signal to evaluate login attempts and detect account sharing patterns. Use the same customer account ID that you used during registration.

#### Customers v1

```curl
curl -X POST https://api.stripe.com/v2/signals/account_evaluations \
  -H "Authorization: Bearer <<YOUR_SECRET_KEY>>" \
  -H "Stripe-Version: 2026-11-18.preview" \
  --json '{
    "account_details": {
        "customer": "{{CUSTOMER_ID}}"
    },
    "requested_signals": [
        "user_account_sharing"
    ],
    "account_activity_details": {
        "data": {
            "type": "login_attempt",
            "login_attempt": {
                "client_details": {
                    "radar_session": "{{RADAR_SESSION_ID}}"
                }
            }
        }
    }
  }'
```

#### Accounts v2

```curl
curl -X POST https://api.stripe.com/v2/signals/account_evaluations \
  -H "Authorization: Bearer <<YOUR_SECRET_KEY>>" \
  -H "Stripe-Version: 2026-11-18.preview" \
  --json '{
    "account_details": {
        "account": "{{CUSTOMER_ACCOUNT_ID}}"
    },
    "requested_signals": [
        "user_account_sharing"
    ],
    "account_activity_details": {
        "data": {
            "type": "login_attempt",
            "login_attempt": {
                "client_details": {
                    "radar_session": "{{RADAR_SESSION_ID}}"
                }
            }
        }
    }
  }'
```

The response includes the evaluated signal and an evaluation ID. This login response excerpt uses an illustrative score.

```json
{
  "id": "acctevl_456",
  "object": "v2.signals.account_evaluation",
  "requested_signals": ["user_account_sharing"],
  "pending_signals": [],
  "evaluated_signals": {
    "user_account_sharing": {
      "score": "65.0",
      "risk_level": "elevated"
    }
  }
}
```

Save `acctevl_456` from the response’s `id` to [report the decision](https://docs.stripe.com/radar/customer-account-evaluations.md#report-outcome) for this attempt.

### Handle session creation failures (optional) 

Radar Session creation can fail or time out because of an ad blocker or network error. If this happens, you can still request an evaluation by passing the user’s IP address using `client_details.data` instead of `client_details.radar_session`. You can also include `user_agent` and `referrer` to improve signal quality. For `referrer`, use `document.referrer` from the client if available.

```curl
curl -X POST https://api.stripe.com/v2/signals/account_evaluations \
  -H "Authorization: Bearer <<YOUR_SECRET_KEY>>" \
  -H "Stripe-Version: 2026-11-18.preview" \
  --json '{
    "account_details": {
        "customer": "{{CUSTOMER_ID}}"
    },
    "requested_signals": [
        "user_multi_accounting"
    ],
    "account_activity_details": {
        "data": {
            "type": "registration_attempt",
            "registration_attempt": {
                "client_details": {
                    "data": {
                        "ip": "203.0.113.42",
                        "user_agent": "Mozilla/5.0 ...",
                        "referrer": "https://example.com/signup"
                    }
                }
            }
        }
    }
  }'
```

This fallback provides less device information than a Radar Session. Check the client library error and whether your browser or network blocks requests to Stripe, then retry session creation after correcting the issue. See [Radar Session setup and client examples](https://docs.stripe.com/radar/radar-session.md#setup) to check your integration.

### Risk signals

Stripe returns risk signals in the response based on the evaluation type. Use these signals to make informed decisions about allowing or blocking the action.

| Evaluation type | Signal requested | Description |
| --- | --- | --- |
| `registration_attempt` | `user_multi_accounting` | Risk that the same end customer is registering multiple times |
| `login_attempt` | `user_account_sharing` | Risk that the same account is being used from multiple locations simultaneously |

### Score interpretation

Each signal returns a `score` from 0 to 100 and a corresponding `risk_level` that categorizes the score into a qualitative band. Use the `risk_level` to make quick decisions, or use the raw `score` for fine-grained control.

| Risk level | Score range | Description |
| --- | --- | --- |
| `highest` | 75–100 | Indicates a high risk of abuse. Consider blocking or requiring additional verification. |
| `elevated` | 65–74 | Indicates an elevated risk of abuse. Consider applying additional friction or review. |
| `normal` | 0–64 | Indicates typical risk. No additional action recommended. |

### Entityless evaluations 

If you can’t create a `Customer` or customer-configured v2 `Account` at registration time, pass `account_details.data.contact_email` instead of `account_details.customer` or `account_details.account` to request `user_multi_accounting`. For `user_account_sharing`, reference a `Customer` or customer-configured v2 `Account`.

> Use a `Customer` or `Account` object whenever possible. It helps Stripe make more accurate risk assessments over time.

Because Stripe has no ID to look up prior activity for an entityless request, you must include the current registration attempt (with its `client_details`) in the same request through `account_activity_details`. Stripe can’t fall back to a previously reported activity as it can for a `Customer` or `Account`.

#### Example of an entityless registration flow

```curl
curl -X POST https://api.stripe.com/v2/signals/account_evaluations \
  -H "Authorization: Bearer <<YOUR_SECRET_KEY>>" \
  -H "Stripe-Version: 2026-11-18.preview" \
  --json '{
    "account_details": {
        "data": {
            "contact_email": "jenny.rosen@example.com"
        }
    },
    "requested_signals": [
        "user_multi_accounting"
    ],
    "account_activity_details": {
        "data": {
            "type": "registration_attempt",
            "registration_attempt": {
                "client_details": {
                    "radar_session": "{{RADAR_SESSION_ID}}"
                }
            }
        }
    }
  }'
```

## Report outcome

After you act on an account evaluation, report the decision you made. Your feedback can help Stripe improve future risk assessments, especially when you know something about the customer that the score doesn’t reflect.

For example, if you allow a login from a customer you know is legitimate despite a high risk score, reporting `allowed` helps Stripe identify a potential false positive. If you block a registration because you recognize abuse despite a low score, reporting `blocked` helps Stripe identify abuse the evaluation might have missed.

Create an `AccountActivity` with the matching `registration_decision` or `login_decision` type. Set `account_evaluation` to the `acctevl_` ID returned in the corresponding evaluation response. The registration example uses `acctevl_123` from the registration response. For the login example, use `acctevl_456`, set `type` to `login_decision`, and send the status in `login_decision.status`.

You can omit `account_evaluation` when providing `account_details`, but Stripe then records the decision without associating it with a specific evaluation. Include the ID when reporting feedback on an evaluation.

#### Customers v1

```curl
curl -X POST https://api.stripe.com/v2/signals/account_activities \
  -H "Authorization: Bearer <<YOUR_SECRET_KEY>>" \
  -H "Stripe-Version: 2026-11-18.preview" \
  --json '{
    "account_details": {
        "customer": "{{CUSTOMER_ID}}"
    },
    "account_evaluation": "acctevl_123",
    "type": "registration_decision",
    "registration_decision": {
        "status": "blocked"
    }
  }'
```

#### Accounts v2

```curl
curl -X POST https://api.stripe.com/v2/signals/account_activities \
  -H "Authorization: Bearer <<YOUR_SECRET_KEY>>" \
  -H "Stripe-Version: 2026-11-18.preview" \
  --json '{
    "account_details": {
        "account": "{{CUSTOMER_ACCOUNT_ID}}"
    },
    "account_evaluation": "acctevl_123",
    "type": "registration_decision",
    "registration_decision": {
        "status": "blocked"
    }
  }'
```

### Status values

| Status | When to use | Example |
| --- | --- | --- |
| `allowed` | You allowed the registration or login to proceed without restrictions. | A user registers and receives full access to your platform. |
| `restricted` | You allowed the registration or login to proceed, but applied restrictions based on the risk signal. | A new account gains access but receives fewer promotional credits, is placed on a probationary tier, or has limited access to certain features until additional verification. |
| `blocked` | You blocked the registration or login entirely. The user wasn’t granted access. | A registration attempt is rejected outright, and the user can’t create an account. |

## Retrieve an evaluation 

You can [retrieve an AccountEvaluation](https://docs.stripe.com/api/v2/signals/account-evaluations/retrieve.md?api-version=preview) for up to 180 days after the evaluation was created. This period starts at evaluation creation, not customer account creation.

## Test your integration

Use a `Customer` with one of the following test email addresses in your account evaluation requests to simulate specific risk scores in a sandbox:

| Email address | Risk level | Score |
| --- | --- | --- |
| `high_scoring_email@example.com` | `highest` | 80 |
| `elevated_scoring_email@example.com` | `elevated` | 65 |
| `normal_scoring_email@example.com` | `normal` | 20 |

## Reuse the customer for payments

If you later [create a PaymentIntent](https://docs.stripe.com/api/payment_intents/create.md), pass the same ID you used for the evaluation: `customer` for a v1 Customer or `customer_account` for a v2 Account configured as a customer.

## Integrate with Better Auth 

If your application uses Better Auth, use the [Radar Better Auth plugin](https://github.com/stripe/radar-better-auth-plugin) to evaluate email and password signups for multi-account abuse and logins for account sharing abuse. The plugin uses the v2 Account Evaluations API.

The plugin is available on npm as [@stripe/radar-better-auth](https://www.npmjs.com/package/@stripe/radar-better-auth). For requirements, installation, configuration, and Customer mapping, follow the [integration instructions in the repository](https://github.com/stripe/radar-better-auth-plugin/tree/main/packages/account-evaluations).

## Review results in the Dashboard 

After you start sending evaluations, use the [Radar overview](https://dashboard.stripe.com/radar) to monitor customer account abuse. Under **Customer account fraud**, select **Multi-accounting abuse signups** to review registrations. Select **Account-sharing abuse logins** to review sign-ins.

> Evaluations can take up to 2 days to appear in the **Customer account fraud** section. To view the most recent evaluations, go to [Multi-accounting abuse signups](https://dashboard.stripe.com/radar/multi-accounting-abuse). For account-sharing results, go to [Account-sharing abuse logins](https://dashboard.stripe.com/radar/account-sharing-abuse).

Select a date range, then filter evaluations by score, abuse reason, reported outcome, email address, or customer ID. The chart shows the distribution of evaluation scores over time, and the table shows the evaluations that match your filters. Select a customer ID to view the customer’s details.

Use the summary metrics to review the results:

| Metric | Meaning |
| --- | --- |
| **Multi-accounting abuse rate** or **Account-sharing abuse rate** | The percentage of evaluations that Stripe identifies as abuse during the selected period. Without a reported outcome filter, this metric includes all evaluations in the period and doesn’t change when you filter by score, abuse reason, email, or customer ID. With a reported outcome filter, it includes only evaluations that match your filters. |
| **Reported outcome rate** | The percentage of matching evaluations for which you reported an outcome to Stripe, including allowed, restricted, and blocked outcomes. |

Check the integration health indicator for missing customer email addresses, Radar Sessions, or IP addresses. Hover over the indicator to view issues detected in the past seven days. To improve evaluation quality, provide the missing data and [report the outcomes](https://docs.stripe.com/radar/customer-account-evaluations.md#report-outcome) of your decisions.

### Understand abuse reasons 

Abuse reasons describe patterns associated with an evaluation. Use them with the score to investigate results and filter evaluations in the Dashboard. An abuse reason alone doesn’t confirm abuse, and an evaluation can have multiple reasons or no reason.

| Abuse reason | Meaning | Available for |
| --- | --- | --- |
| **Email reuse** | The same email address was used to register multiple customer accounts with your business in the past seven days. | Multi-accounting abuse |
| **IP reuse** | The same IP address was used to register multiple customer accounts with your business in the past seven days. Customers can share an IP address when using the same network. | Multi-accounting abuse |
| **Device fingerprint reuse** | The same device was used to register multiple customer accounts with your business in the past seven days. | Multi-accounting abuse |
| **Disposable email** | The customer’s email address uses a domain associated with a disposable email service. | Multi-accounting abuse and account-sharing abuse |

Account-sharing evaluations support only the **Disposable email** reason. An empty abuse reason doesn’t indicate that an evaluation has no risk. Use the account-sharing score to assess the result.
