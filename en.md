---
layout: default
title: Privacy Policy
lang: en
---

[Versão em português](./)

# UNSIDR Privacy Policy

*Last updated: 12 December 2026*

UNSIDR is an app that scans a food barcode and shows its ingredients, additives, allergens and the sugar, fat and salt traffic light. This policy explains, in plain language, what data the app uses, why, and who it goes to.

**Summary**
- **Accounts:** we don't ask for your name, email or an account.
- **Your phone:** nothing is stored permanently.
- **Photos:** they only leave your phone when you choose to photograph a label (sent to Anthropic to be read by AI) or to send a product photo (stored and shown to people who scan the same product).
- **Ads and analytics:** we don't sell data, show ads, or use analytics or tracking tools.

### 1. Who is responsible

**Israel Jesus** is the data controller.
Contact: **unsidr.food@gmail.com**

### 2. What data we use and why

**a) Barcode**
- **What happens:** when you scan a product, the app sends the barcode to **Open Food Facts**, a public, non-profit food database based in France, to get the ingredients and nutrition values. The request goes straight from your phone, so Open Food Facts also receives your IP address.
- **Legal basis:** providing the service you asked for.

**b) Label photos (only if you take them)**
- **When:** if the product isn't on Open Food Facts, or is incomplete, you can photograph the ingredient list and the nutrition table.
- **Where they go:** the photos pass through our server (**Supabase**) and are sent to **Anthropic**, the company behind the Claude AI model, so the AI can read the label text.
- **What we keep:** our server **does not store the photos**. It only keeps the result (product name, ingredients, nutrition values), linked to the barcode, so the next person scanning the same product doesn't need to take photos.
- **Legal basis:** providing the service you asked for.

> **Important:** only photograph the label. Don't photograph people, documents, prescriptions or anything personal.

**c) Device code**
- **What it is:** to prevent abuse of the AI reading, which costs us money, the app sends our server a device code. It is the identifier that iOS or Android gives to this app.
- **What it is not:** it isn't your name, phone number or email, and it can't be used to track you across other apps.
- **What it's for:** we store it with the barcode and date of each AI reading, and with the date of each ingredient-explanation request. This lets us apply usage limits (for example, 3 photo readings per week, which reset every Monday).
- **Legal basis:** our legitimate interest in preventing abuse and keeping the service free.

**d) Ingredient names**
- **What happens:** when you open the page of an ingredient we don't know yet, the app sends that ingredient's name (for example, "rice flour") to our server, which asks Anthropic for a short explanation.
- **What we keep:** the explanation is stored for next time.
- **Legal basis:** providing the service you asked for.

**e) IP address and technical logs**
- **Who receives it:** as with any internet connection, our server (Supabase) and Open Food Facts receive your phone's IP address.
- **What we do with it:** we don't use it for anything else.
- **How long:** server logs are deleted after a short time.

**f) Product front photo (only if you send one)**
- **When:** if a product has no photo, you can take a photo of the front of the pack and send it.
- **What we keep:** the photo, on our server (**Supabase**), linked to the barcode, with no time limit. **The photo is public:** anyone who scans the same product in the app sees it. In the future, we may send it to **Open Food Facts**, which publishes product photos under a free licence.
- **Device code:** stored with the photo only for the daily upload limit, and deleted after 30 days. After that, the photo is no longer linked to your device.
- **No hidden data:** before sending, the app saves the photo again, so data such as the location where it was taken is not sent.
- **Legal basis:** your consent, when you tap "Tirar foto e enviar" (take and send photo).

> **Important:** only photograph the pack. Don't photograph people or anything personal.

**g) If you email us**
- **What happens:** if you email us, we use your address and message only to reply.

### 3. Who we share data with

We never sell or rent data. We only send it to:

| Who | What | Where |
|---|---|---|
| **Open Food Facts** (non-profit) | Barcode and IP address, to get product data | France (EU) |
| **Supabase** (our server and database) | Label photos (in transit only), product front photos (stored), device code, barcodes, ingredient names, IP address | Database in Ireland (EU) |
| **Anthropic** (Claude AI) | Label photos and ingredient names, without the device code or IP address | United States |

**Anthropic** processes this data on our behalf:
- it does not use it to train its models;
- it deletes it within 30 days.

The transfer to the United States is covered by Anthropic's Data Processing Addendum, which includes the European Commission's Standard Contractual Clauses.

### 4. How long we keep data

| Data | Period |
|---|---|
| Label photos | Not stored by us. Anthropic deletes them within 30 days. On the phone they only exist as temporary app files |
| Device code and log of readings and photo uploads (barcode and date) | 30 days |
| Product front photo | No limit. It is public and linked to the product, not to you (the device code is deleted after 30 days). To have it removed, email us with the barcode |
| AI reading result for a product, and ingredient explanations | No limit. This is information about the product, not about you, and is not linked to your device |
| Server technical logs | A few days |

The app keeps no history, accounts or personal data on your phone.

### 5. Your rights

Under the GDPR, you have the right to:
- **access** the data we hold about you;
- **correct** it;
- **delete** it;
- **object** to its processing;
- **restrict** its processing.

To make a request, email **unsidr.food@gmail.com**.

Because the app has no accounts, we can only find your data using your **device code**, shown in the app under **Help → About UNSIDR**. Include it in your email. We reply within one month.

You can also complain to your data protection authority. In Portugal, that is the **CNPD** (www.cnpd.pt).

### 6. Ads and tracking

UNSIDR:
- shows no ads;
- doesn't sell data;
- uses no analytics, advertising or cross-app tracking tools;
- uses no automatic crash reporting.

### 7. Children

UNSIDR is not aimed at children under 13 and does not knowingly collect children's data.

### 8. Changes

If this policy changes, we'll update the date at the top. If the change is significant, we'll let you know in the app.
