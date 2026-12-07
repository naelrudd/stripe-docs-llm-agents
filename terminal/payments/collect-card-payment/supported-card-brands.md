# Stripe Terminal global availability

Learn about where you can use Terminal and which payment methods you can accept.

Terminal is available in the following countries1:

- AT
- AU
- BE
- CA
- CH
- CZ
- DE
- DK
- ES
- FI
- FR
- GB
- IE
- IT
- JP
- LU
- MY
- NL
- NO
- NZ
- PT
- SE
- SG
- US

### Available in (Preview)

- BG
- CY
- EE
- GI\*
- HK
- HR
- HU
- LI
- LT
- LV
- MT
- MX\*
- PL
- RO
- SI
- SK

> In countries marked with an asterisk (*), only Tap to Pay is available.

## Payment method availability 

When you integrate Stripe Terminal, you can accept a variety of payment methods. Your reader automatically configures itself to accept the payment methods relevant for its region. When processing an in-person transaction, Terminal requires you to use local currency. Terminal supports NFC-based mobile wallets (Apple Pay, Google Pay, and Samsung Pay).

| Payment method | Payment method type | Terminal location and Stripe account country | Reader types |
| --- | --- | --- | --- |
| Visa | Card | All countries where Terminal is supported | All |
| Mastercard | Card | All countries where Terminal is supported | All |
| American Express | Card | All countries where Terminal is supported, except Malaysia | All |
| Discover & Diners | Card | United States, Canada, Japan, and EMEA | **US**: Stripe M2, Chipper 2X BT, WisePOS E, Stripe Reader S700, Stripe Reader S710, Verifone V660p, Verifone UX700, Verifone P630, Verifone M425, Tap to Pay on iPhone, and Tap to Pay on Android**CA**: WisePad 3, WisePOS E, Stripe Reader S700, Stripe Reader S710, Verifone V660p, Verifone UX700, Verifone P630, Verifone M425, Tap to Pay on iPhone, and Tap to Pay on Android**EMEA**: WisePad 3, WisePOS E, Stripe Reader S700, Stripe Reader S710, Verifone V660p, Verifone UX700, Verifone P630, Tap to Pay on iPhone, and Tap to Pay on Android**JP**: WisePad 3, Stripe Reader S700, Stripe Reader S710, Tap to Pay on iPhone, and Tap to Pay on Android |
| China UnionPay3, 7, 8 | Card | Australia, Austria, Belgium, Canada, Czech Republic, Denmark, Finland, France, Germany, Hong Kong, Ireland, Italy, Luxembourg, Malaysia, Netherlands, New Zealand, Norway, Poland, Portugal, Singapore, Spain, Sweden, Switzerland, United Kingdom, United States | **US, CA**: Stripe M2, WisePad 3, WisePOS E4, Stripe Reader S700, Stripe Reader S710, Verifone V660p, Verifone UX700, Verifone P630, and Verifone M425**AU, MY, NZ, SG**: WisePad 3, Stripe Reader S700, and Stripe Reader S710**HK**: WisePad 3, Stripe Reader T600, Stripe Reader S710, Tap to Pay on iPhone, and Tap to Pay on Android**AT, BE, CZ, DK, FI, FR, DE, IE, IT, LU, NL, NO, PL, PT, ES, SE, CH, GB**: WisePad 3, Stripe Reader S700, and Stripe Reader S710 |
| [eftpos](https://docs.stripe.com/terminal/payments/regional.md?integration-country=AU#eftpos-payments) | Card | Australia | WisePad 3, WisePOS E, Stripe Reader S700, Stripe Reader S710, Verifone V660p, Verifone UX700, Verifone P630, Tap to Pay on iPhone, and Tap to Pay on Android |
| [girocard](https://docs.stripe.com/terminal/payments/regional.md?integration-country=DE#girocard-payments) | Card | Germany | WisePad 3, Stripe Reader S700, Stripe Reader S710 |
| [Cartes Bancaires](https://docs.stripe.com/terminal/payments/regional.md?integration-country=FR#cartes-bancaires-payments) | Card | France | WisePad 3, Stripe Reader S700, Stripe Reader S710, Tap to Pay on iPhone, and Tap to Pay on Android |
| [Interac](https://docs.stripe.com/terminal/payments/regional.md?integration-country=CA#interac-payments) | Card | Canada | WisePad 3, WisePOS E, Stripe Reader S700, Stripe Reader S710, Verifone V660p, Verifone UX700, Verifone P630, Verifone M425, Tap to Pay on iPhone, and Tap to Pay on Android |
| JCB5 | Card | United States, Canada, Australia, New Zealand, and Japan | **US**: Stripe M2, WisePad 3, WisePOS E4, Stripe Reader S700, Stripe Reader S710, Verifone V660p, Verifone UX700, Verifone P630, Verifone M425, and Tap to Pay on iPhone**CA**: Stripe M2, WisePad 3, WisePOS E4, Stripe Reader S700, Stripe Reader S710, Verifone V660p, Verifone UX700, Verifone P630, and Verifone M425**AU**: Stripe M2, WisePad 3, WisePOS E4, Stripe Reader S700, Stripe Reader S710, Verifone V660p, Verifone UX700, and Verifone P630**NZ**: Stripe M2, WisePad 3, WisePOS E4, Stripe Reader S700, and Stripe Reader S710**JP**: WisePad 3, Stripe Reader S700, Stripe Reader S710, Tap to Pay on iPhone, and Tap to Pay on Android |
| Maestro | Card | All non-US countries where Terminal is supported. As of July 2023, new Maestro cards aren’t issued. Expired cards will be replaced with Debit Mastercard. | WisePad 3, WisePOS E, Stripe Reader S700, Stripe Reader S710, Verifone V660p, Verifone UX700, Verifone P630, Tap to Pay on iPhone, and Tap to Pay on Android |
| [WeChat Pay](https://docs.stripe.com/payments/wechat-pay.md) | Wallet | Australia, Austria, Belgium, Canada, Denmark, Finland, France, Germany, Ireland, Italy, Japan, Luxembourg, Netherlands, Norway, Portugal, Singapore, Spain, Sweden, Switzerland, United Kingdom, United States | Stripe M2, WisePad 3, WisePOS E, Stripe Reader S700, Stripe Reader S710, Verifone V660p, Verifone UX700, Verifone P630, Tap to Pay on Android, Tap to Pay on iPhone |
| [Affirm](https://docs.stripe.com/payments/affirm.md) | Buy now, pay later | United States, Canada, and United Kingdom | Stripe M2, WisePad 3, WisePOS E, Stripe Reader S700, Stripe Reader S710, Verifone V660p, Verifone UX700, Verifone P630, Tap to Pay on Android, Tap to Pay on iPhone |
| [PayNow](https://docs.stripe.com/payments/paynow.md) | Real-time payments | Singapore | Stripe M2, WisePad 3, WisePOS E, Stripe Reader S700, Stripe Reader S710, Verifone V660p, Verifone P630, Tap to Pay on Android, Tap to Pay on iPhone |

1Review the [region specific requirements](https://docs.stripe.com/terminal/payments/regional.md) of the country you’re integrating in.

3China UnionPay is supported over the Discover network in the United States and Canada.

4The WisePOS E only supports China UnionPay and JCB for EMV chip transactions where the card is inserted into the reader. Contactless isn’t supported.

5JCB is accepted through the Discover network in the United States and the American Express network in Canada, Australia, and New Zealand.

7China UnionPay is available in public preview in Hong Kong on WisePad 3, Stripe Reader T600, Stripe Reader S710, Tap to Pay on iPhone, and Tap to Pay on Android. It’s in private preview in select Asia-Pacific countries (Australia, Malaysia, New Zealand, and Singapore) and European countries (Austria, Belgium, Czech Republic, Denmark, Finland, France, Germany, Ireland, Italy, Luxembourg, Netherlands, Norway, Poland, Portugal, Spain, Sweden, Switzerland, and the United Kingdom). To request access to the private preview, [contact Stripe Sales](https://stripe.com/contact/sales).

8[Offline mode](https://docs.stripe.com/terminal/features/operate-offline/overview.md) isn’t supported for China UnionPay mono-branded cards.
