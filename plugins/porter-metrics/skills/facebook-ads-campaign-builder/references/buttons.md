# Buttons

### `cta_type` — only these 15

`SIGN_UP`, `LEARN_MORE`, `SHOP_NOW`, `BUY_NOW`, `BOOK_TRAVEL`, `GET_QUOTE`, `SUBSCRIBE`,
`APPLY_NOW`, `CONTACT_US`, `GET_OFFER`, `LIKE_PAGE`, `WATCH_MORE`, `DOWNLOAD`,
`WHATSAPP_MESSAGE`, `MESSAGE_PAGE`.

The param is `cta_type` (not `call_to_action` / `call_to_action_type`).

**Click-to-message ads.** `WHATSAPP_MESSAGE` ("Send WhatsApp message") and `MESSAGE_PAGE`
("Send message" on Messenger) open a chat. An ad set that optimizes for conversations
(`destination_type` `WHATSAPP` / `MESSENGER`) rejects any other button. The connector fills
`app_destination` and the link itself; put the chat's opening message in `page_welcome_message`.

**Replicating an existing ad** (same button, welcome message and structure, new media / copy /
UTMs): `facebook_ads.ad_duplicate` with `ad_id` and the target `adset_id` (the copy is created
`PAUSED`), then `facebook_ads.ad_update` on `copied_ad_id` with the complete new creative. Do this
instead of sending the user to Ads Manager to duplicate by hand.

| Brief says / other Meta CTA | Use |
|---|---|
| Get started, `GET_STARTED` | `LEARN_MORE` (`SIGN_UP` on a lead form) — `GET_STARTED` is not accepted |
| Order now, Shop now | `SHOP_NOW` · Buy now, Purchase → `BUY_NOW` |
| WhatsApp, Send WhatsApp message | `WHATSAPP_MESSAGE` · Send message, Messenger, `SEND_MESSAGE` → `MESSAGE_PAGE` |
| Call now | `CONTACT_US` |
| See menu, See more, Open link, no button | `LEARN_MORE` |
| Register, Join → `SIGN_UP` · Request a quote → `GET_QUOTE` · Apply → `APPLY_NOW` · Claim offer → `GET_OFFER` · Watch video → `WATCH_MORE` · Get the app → `DOWNLOAD` | |
| Donate, RSVP, Install app, Directions | no equivalent — ask the user to pick one of the 15 |

| Objective | Default | Also fine |
|---|---|---|
| `OUTCOME_AWARENESS` | `LEARN_MORE` | `WATCH_MORE`, `LIKE_PAGE` |
| `OUTCOME_TRAFFIC` | `LEARN_MORE` | `SHOP_NOW`, `SIGN_UP`, `GET_QUOTE`, `CONTACT_US`, `GET_OFFER`, `DOWNLOAD`, `BOOK_TRAVEL` |
| `OUTCOME_ENGAGEMENT` | `LIKE_PAGE` | `LEARN_MORE`, `WATCH_MORE` |
| `OUTCOME_LEADS` (form) | `SIGN_UP` | `LEARN_MORE`, `APPLY_NOW`, `GET_QUOTE`, `SUBSCRIBE`, `DOWNLOAD`, `CONTACT_US`, `GET_OFFER` |
| `OUTCOME_SALES` | `SHOP_NOW` | `BUY_NOW`, `GET_OFFER`, `SUBSCRIBE` |
