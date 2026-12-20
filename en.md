---
layout: default
title: Privacy Policy
lang: en
---

[Versão em português](./)

# UNSIDR Privacy Policy

*Last updated: 20 December 2026*

UNSIDR is an app that scans a food barcode and shows its ingredients, additives, allergens and the sugar, fat and salt traffic light. This policy explains, in plain language, what data the app uses, why, and who it goes to.

**Summary**

- **Account:** optional. Scanning products and subscribing to UNSIDR Plus work without an account.
- **Your phone:** the app stores on your phone only what it needs to keep you signed in and to know whether your subscription is active.
- **Photos:** they only leave your phone when you choose to photograph a label or to send a photo of a product.
- **Payments:** they are handled by the store: Apple on iPhone, Google Play on Android. We never see your card or your payment details.
- **Ads and analytics:** we don't sell data, we don't show ads, and we don't do analytics or tracking. On Android, Google's barcode scanner sends Google some technical data (see section 2, item j).

### 1. Who is responsible

**Israel Jesus** is the data controller. Contact: **unsidr.food@gmail.com**

### 2. What data we use and why

**a) Barcode**

- When you scan a product, the app sends the barcode to **Open Food Facts**, a public, non-profit database based in France, to get the ingredients and nutrition values. The request goes from your phone, so Open Food Facts also receives your IP address.
- Legal basis: providing the service you asked for.

**b) Label photos (only if you take them)**

- If the product isn't on Open Food Facts, or its information is incomplete, you can photograph the ingredients list and the nutrition table.
- The photos go through our server (**Supabase**) and are sent to **Anthropic**, the company behind the Claude AI model, so the AI can read the text on the label.
- Our server **does not keep the photos**. It only keeps the result (product name, ingredients and nutrition values), linked to the barcode, for the next person who scans the same product.
- Legal basis: providing the service you asked for.

> **Important:** photograph only the label. Don't photograph people, documents, prescriptions or anything personal.

**c) Device code and scan log**

- To prevent abuse of AI reading, which has a cost, the app sends our server a device code: the identifier that the iPhone or Android device gives this app. It isn't your name, your phone number or your email, and it can't be used to follow you in other apps.
- For each AI reading we keep the device code, the barcode and the date. If you have an account, we also keep the account identifier; if you subscribe without an account, the anonymous purchase identifier (see point g). This is used to count the limits: 3 free readings per week, or 20 per day and 200 per month with UNSIDR Plus.
- Legal basis: our legitimate interest in preventing abuse and keeping free reading available.

**d) Ingredient names**

- When you open the card for an ingredient we don't know yet, the app sends the name of that ingredient to our server, which asks Anthropic for a short explanation. The explanation is kept for next time. For the daily limit on explanations, we also keep the device code and the date, for 30 days.
- Legal basis: providing the service you asked for.

**e) Photo of the front of a product (only if you send it)**

- If a product has no photo, you can photograph the front of the pack and send it.
- The photo stays on our server, linked to the barcode. **Before other people can see it, we review the photo.** While it waits for review, only you see it, on your device.
- **If it is approved, it becomes public, with no time limit:** anyone who scans the same product in the app sees it. **If it is rejected, it is deleted.**
- For the review, we receive the photo and the barcode by email (sent by **Resend**), without the device code.
- The device code is kept with the photo only for the daily upload limit, and is deleted after 30 days.
- Before sending, the app saves the photo again, without hidden data such as location.
- Legal basis: your consent, when you tap "Tirar foto e enviar" (take photo and send).

**f) Account (optional)**

- You can create an account to use UNSIDR Plus on other devices. There are two ways:
  - **Email:** we send you a 6-digit code, with no password. The email is sent by **Resend**.
  - **Sign in with Apple:** Apple gives us an identifier for your Apple account and an email. You can choose to hide your email: in that case we receive an Apple forwarding address. We don't ask for your name.
- We keep your email, the account dates, the devices linked to the account and your choice about news.
- **News by email:** only if you tick the box, which starts unticked. You can turn it off at any time in **Conta** (Account).
- Legal basis: the contract (providing the account you asked for); for news, your consent.

**g) UNSIDR Plus subscription**

- Payment is made through the store: on iPhone, through **Apple**, with your Apple account; on Android, through **Google Play**, with your Google account. We don't receive your card or payment details.
- To know whether the subscription is active, we use **RevenueCat**, a service that confirms purchases with Apple or Google. RevenueCat receives the purchase data (product, price, dates, renewal status) and an identifier: your account's, if you have an account, or an anonymous identifier created by the app, if you don't. This anonymous identifier has no name or email.
- On our server we keep only: the product, the end date, whether it renews and whether it is a test purchase.
- Legal basis: the contract (providing the subscription you bought).

**h) IP address and technical logs**

- As with any internet connection, our server, Open Food Facts and RevenueCat receive your phone's IP address. We don't use it for anything else. Technical logs are deleted after a few days.

**i) If you write to us**

- We use your address and your message only to reply to you.

**j) Barcode scanner on Android (ML Kit, by Google)**

- On Android, the app reads barcodes with **ML Kit**, a Google tool. The camera image is analysed on your phone and is not sent to Google.
- ML Kit sends Google technical data: phone model and Android version, app name and version, an identifier for this installation (not intended to identify you), response times and error codes. Google uses it for diagnostics and usage analytics of ML Kit. We don't receive it.
- On iPhone, the app doesn't use ML Kit.
- Legal basis: our legitimate interest in having a barcode scanner that works well.

### 3. Who we share data with

We don't sell or rent data to anyone. We only send it to these providers, who process it on our behalf:

| Who | What | Where |
|---|---|---|
| **Open Food Facts** (non-profit association) | Barcode and IP address | France (EU) |
| **Supabase** (our server) | Label photos (in transit only), front photos, device code, account, subscription, IP address | Database in Ireland (EU); US company |
| **Anthropic** (Claude AI) | Label photos and ingredient names, without the device code, the account or the IP address | USA |
| **Resend** (email delivery) | Email and the sign-in code; front photos sent in, so we can review them | Sent from Ireland; US company |
| **RevenueCat** (purchase confirmation) | Account or anonymous identifier, purchase data, IP address | USA |
| **Apple** (iPhone) | Subscription payment and Sign in with Apple, under Apple's policy | — |
| **Google** (Android) | Subscription payment on Google Play and ML Kit technical data, under Google's policy | — |

Anthropic does not use this data to train models and deletes it within 30 days. Transfers to the USA are protected by these providers' data processing agreements, with the Standard Contractual Clauses approved by the European Commission.

### 4. How long we keep data

| Data | Period |
|---|---|
| Label photos | We don't keep them. Anthropic deletes them within 30 days |
| Log of readings, sent photos and explanation requests (device code, barcode, date, account or anonymous identifier) | 30 days |
| Photo of the front of a product | Awaiting review: until it is reviewed. Approved: no time limit, it is public and linked to the product (to have it deleted, write to us with the barcode). Rejected: deleted |
| Results of AI readings and ingredient explanations | No time limit. This is information about the product, not about you |
| Account (email, dates, linked devices, news) and subscription status | Until you delete the account. Deleting the account is immediate |
| Status of a subscription bought without an account | Until 30 days after the subscription ends |
| Server technical logs and Resend delivery logs | A few days |

Apple, Google and RevenueCat keep purchase records, and Google keeps the ML Kit technical data, under their own policies and legal obligations (for example, tax).

### 5. Your rights

Under the GDPR, you have the right to access your data, correct it, delete it, object to and restrict its processing, and to the portability of your account data.

- **Delete your account:** in the app, under **Conta → Apagar conta** (Account → Delete account). This deletes the account, the linked devices, the subscription status and the anonymous identifier linked to the account. If you signed in with Apple, we also cut the link to your Apple account. If you no longer have the app, see how to ask by email in [Delete your account](delete-account/).
- **Deleting your account does not cancel your subscription.** To cancel it: on iPhone, Settings → your name → Subscriptions; on Android, Google Play → your profile icon → Payments & subscriptions → Subscriptions.
- For other requests, write to **unsidr.food@gmail.com**. Without an account, we can only find you by your **device code**, which is in **Ajuda → Sobre a UNSIDR** (Help → About UNSIDR). We reply within one month.
- You can complain to the Portuguese data protection authority, the **Comissão Nacional de Proteção de Dados (CNPD)**, at www.cnpd.pt.

### 6. Ads and tracking

UNSIDR doesn't show ads, doesn't sell data, doesn't use advertising or cross-app and cross-site tracking tools, and doesn't collect usage analytics or automatic crash reports for us. The only exception is the technical data that ML Kit sends to Google on Android (see section 2, item j).

### 7. Children

UNSIDR is not aimed at children under 13 and does not knowingly collect children's data. You must be 13 or older to create an account.

### 8. Changes

If this policy changes, we'll update the date at the top. If the change is significant, we'll let you know in the app.
