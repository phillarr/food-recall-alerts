# Food Recall Alerts

Get official French food recall notices as clear English alerts in Slack: what was recalled, the risk, who is most at risk, what to do, and the link to the official notice.

<!-- Once the video is published, add the badge and thumbnail (and whitelist thumbnail.jpg):
[![Watch the video](https://img.shields.io/badge/YouTube-Watch%20the%20walkthrough-red?logo=youtube)](<VIDEO_URL>)

[![Watch the video on YouTube](thumbnail.jpg)](<VIDEO_URL>)
-->

```
🇫🇷 Food recall in France: vacuum-packed herring fillet (Filet de hareng (conditionné sous-vide))
Brand: E. Leclerc| Sold in: TARN (81)
Risk: Histamine level above the target value was detected during a self-check, posing a risk of endogenous toxins (histamine).
Most at risk: not stated
What to do: Stop consuming the product, stop using it, return it to the point of sale, contact the point of sale, contact the consumer service, and destroy the product.
Health advice: Histamine food poisoning appears within half an hour to a few hours after eating the food and presents as acute allergy-like symptoms: facial flushing and swelling, headache, feeling of heat and malaise, and digestive signs (nausea, vomiting, diarrhea). People with an allergic predisposition must absolutely avoid these foods and, if such symptoms appear, consult the emergency department without delay.
Official notice (in French): https://rappel.conso.gouv.fr/fiche-rappel/24197/Interne
```

---

## How it works

A [Make](https://www.make.com) scenario with 5 modules and no filters, scheduled every 6 hours:

```
RSS › Watch RSS feed items          (RappelConso food recall feed)
  → HTTP › Make a request           (GET the recall page)
  → Text parser › HTML to text      (clean the page)
  → Anthropic Claude › Create a Message   (extract 9 fields, in English, as JSON)
  → Slack › Send a Message          (formatted alert + official link)
```

| # | Step | Role |
|---|------|------|
| 1 | RSS › Watch RSS feed items | Watches `https://rappel.conso.gouv.fr/rss?categorie=01` for new recalls. Maximum number of returned items: 1. |
| 2 | HTTP › Make a request | `GET {{1.rssFields.link}}`: downloads the full recall page. No authentication. |
| 3 | Text parser › HTML to text | Turns the page HTML (`{{9.data}}`) into plain text, with uppercase headings. |
| 4 | Anthropic Claude › Create a Message | Reads the title and the notice text, returns one JSON object with 9 fields in English. |
| 5 | Slack › Send a Message | Posts the alert to a public channel, with Slack markdown. |

The source is [RappelConso](https://rappel.conso.gouv.fr), the French government's product recall website. Its data is published as open data under the Licence Ouverte / Open Licence ([details](https://rappel.conso.gouv.fr/support/open-data)).

---

## Setup

### Prerequisites
- A Make account
- An Anthropic API key, for the Anthropic Claude connection in Make
- A Slack workspace, with a public channel for the alerts

### 1. Import the workflow
In Make, create a new scenario, open the `⋯` menu and choose **Import Blueprint**, then select `Food_Recall_Alerts.json`.
After you import it, reconnect your own connections. The IDs in the file only exist in the original account.

### 2. Configure the steps
- **RSS**: URL `https://rappel.conso.gouv.fr/rss?categorie=01`, maximum number of returned items `1`. No user name or password. To follow another category or a keyword, take the feed URL from the "Flux RSS" menu on rappel.conso.gouv.fr.
- **HTTP**: URL `{{1.rssFields.link}}`, method GET, no authentication. Parse response: **No** (the raw HTML goes to the next step). Stop on HTTP error: Yes. Follow redirects: Yes. Timeout: 40 s. Request compressed content: Yes.
- **Text parser (HTML to text)**: HTML `{{9.data}}`, uppercase headings: Yes, new line: LF.
- **Anthropic Claude (Create a Message)**: pick your connection. Model `claude-haiku-5-5`, max tokens `800`, temperature `0`, thinking disabled, output format text. The prompt (single user message) asks for these fields, using only the notice:

  | Field | Content |
  |---|---|
  | `product` | product name exactly as written |
  | `product_en` | short English description |
  | `brand` | brand as written, or `unbranded` if the notice says "sans marque" |
  | `risk_type` | `pathogen`, `undeclared_allergen`, `foreign_body`, `chemical`, `labeling` or `other` |
  | `risk_en` | one sentence on the stated risk |
  | `at_risk_en` | groups the notice says should be especially careful, or `not stated` |
  | `what_to_do_en` | English translation of "Conduite à tenir par le consommateur" |
  | `health_advice_en` | at most two sentences from "Préconisation sanitaire", keeping the "when to see a doctor" instruction as stated |
  | `sold_in` | the sale area only |

  Inputs: `Recall title: {{1.title}}` and `Recall notice: {{7.text}}`.
- **Slack (Send a Message)**: pick your connection, channel type **Public channel**, then select your channel from the list (the channel was removed from the file). Markdown: Yes. The text maps `{{8.jsonResponse.<field>}}` for each field, and ends with `{{1.rssFields.link}}`.
- **Schedule**: every 6 hours (scenario settings), then switch the scenario on.

---

## Test it

1. Open the scenario and click **Run once**.
2. Each module should show a bubble with 1 operation. Click a bubble to inspect its input and output.
3. Check the Anthropic Claude output: one JSON object, nine fields, `not stated` when something is missing.
4. Open your Slack channel, read the alert, and compare it with the official notice using the link.
5. When everything matches, switch the scenario to active.

---

## Notes

- **AI can make mistakes.** The summary or translation may miss or change a detail of the recall (product, lots, risk, advice). Always read the official notice, linked in every alert, before you act, especially for anything about your health. This project is provided as is, with no guarantee of accuracy.
- Each run handles one new recall (maximum number of returned items = 1). Raise it if you want more recalls per run.
- The scenario has no filter: every new item in the feed produces one alert.

---

## License

[MIT](LICENSE)
