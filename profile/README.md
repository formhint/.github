<p align="center">
  <a href="https://formhint.com/"><img src="https://formhint.com/og.png?v=2" width="640" alt="formhint: free address autocomplete for checkout forms, in more than 200 countries"></a>
</p>

# formhint

formhint is a free address autocomplete API and checkout widget for more than 200 countries and territories. While a customer types, it suggests the street, house number, postcode and city, fills a state or province field and returns coordinates. In Europe and in ten countries with dense data, the United States, Canada and Australia among them, it also points out an address whose parts don't fit together.

The same API checks email addresses (mail server, disposable and role mailboxes, a fix for a mistyped domain), phone numbers by each country's numbering plan and IBANs with their bank and BIC. It also flags keyboard mash and test entries in name, company, street and city fields.

Notes are hints for the customer. They never block an order, because a newly built house can be missing from the address data.

## Free, with the limits written down

Every account can create up to 5 API keys, each with 20,000 requests per day. There is no trial period and no card to enter. The server keeps no access log and never stores what customers type; it counts requests per key and day.

[Create a free account](https://formhint.com/register/) · [Pricing and limits](https://formhint.com/pricing/)

## Repositories

| Repository | For | What it does |
| --- | --- | --- |
| [formhint-woocommerce](https://github.com/formhint/formhint-woocommerce) | WooCommerce (WordPress) | Address suggestions and field checks in the block checkout, the classic checkout and My account |
| [formhint-shoptet](https://github.com/formhint/formhint-shoptet) | Shoptet | Add-on for checkout step 2, registration and the customer's account settings |
| [formhint-nette-forms](https://github.com/formhint/formhint-nette-forms) | Nette Forms (PHP) | Composer package with a DI extension, field marks and Czech and Slovak notes |
| [formhint-mcp](https://github.com/formhint/formhint-mcp) | Claude, ChatGPT, Cursor, VS Code, Gemini CLI | Setup for the remote MCP server with 11 tools, from address validation to IBAN checks |

formhint runs the API and the address index as a hosted service. These repositories hold the integrations: the WooCommerce plugin under GPLv2 or later, the rest under MIT.

## Quick start

```html
<script src="https://api.formhint.com/widget.js" defer></script>
<script>
  addEventListener("DOMContentLoaded", () => {
    FormHint.attach({ key: "pk_…", country: "sk", street: "#street", number: "#number", zip: "#zip", city: "#city" });
  });
</script>
```

The widget attaches to the fields a form already has and adds no inputs of its own. The [demo and setup guide](https://formhint.com/demo/) covers fields, countries, styling and CSP.

## For AI assistants

A remote MCP server runs at `https://api.formhint.com/mcp`. It gives Claude, ChatGPT, Cursor, VS Code and other MCP clients tools such as `validate_address`, `search_address`, `validate_email`, `validate_phone` and `validate_iban`, with the same free key and daily quota.

```sh
claude mcp add --transport http formhint https://api.formhint.com/mcp \
  --header "Authorization: Bearer pk_your_key"
```

## Documentation

- [API documentation](https://formhint.com/docs/): every endpoint, its parameters and errors
- [llms-full.txt](https://formhint.com/llms-full.txt): the whole API reference in one Markdown file for coding agents
- [MCP server](https://formhint.com/mcp/): setup for each client
- [Blog](https://formhint.com/blog/): measurements from building the API, such as [address validation false positives by country](https://formhint.com/blog/address-validation-false-positives/) and [open address data in Europe](https://formhint.com/blog/open-address-data-europe/)

## In other languages

[Našepkávač adries zadarmo pre e-shopy](https://formhint.com/sk/) (slovenčina) · [Našeptávač adres zdarma pro e-shopy](https://formhint.com/cs/) (čeština) · [Adress-Autovervollständigung: kostenlose API](https://formhint.com/de/) (Deutsch) · [API d’autocomplétion d’adresse gratuite](https://formhint.com/fr/) (français) · [API gratis de autocompletado de direcciones](https://formhint.com/es/) (español) · [Darmowe API do autouzupełniania adresów](https://formhint.com/pl/) (polski) · [Ingyenes címkiegészítő API az egész világra](https://formhint.com/hu/) (magyar)

Questions and bug reports: open an issue in the repository it concerns, or write to [info@formhint.com](mailto:info@formhint.com).
