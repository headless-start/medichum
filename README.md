# MediChum

MediChum gives a pharmacy its own website, where customers see which medicines are in the shop this week. The shop keeps it up to date itself: once a week the shopkeeper uploads the stock file on the dashboard. The same dashboard answers questions about years of old bills.

**[See the website](https://medichum.vercel.app)** or **[try the shopkeeper's dashboard](https://medichum.vercel.app/dashboard)**. Both are open to everyone, without an account. To get it for your own pharmacy, [write to me](#get-it-for-your-pharmacy).

![The website: a search for medicines, a pill box that shows how many days the list is still good for, and cards with opening hours, licence, pharmacist and stock date](pictures/website.png)

*The demo is the blueprint for a real shop's version. Its shop, people, licences and figures are invented, and most of the medicine names are real.*

## The problem

In October 2026 the drug administration of Uttar Pradesh told every retail pharmacy in the state to have a public website ([GKToday](https://www.gktoday.in/uttar-pradesh-orders-online-disclosure-by-pharmacies/), and [Aaj Tak](https://www.aajtak.in/uttar-pradesh/story/uttar-pradesh-fsda-pharmacy-transparency-pricing-website-ntc-dhrj-rpti-2662219-2026-10-05) in Hindi). It has to show the licence, the pharmacist with photo and registration number, and the stock, updated every week. The address and a QR code go on the counter. In December, 32 medical stores in Rampur got notices because they had no QR code ([Amar Ujala, in Hindi](https://www.amarujala.com/uttar-pradesh/rampur/notices-issued-to-32-medical-store-operators-for-failing-to-display-qr-codes-rampur-news-c-282-1-rmp1027-187533-2026-12-22)).

The stock is the hard part. The sample shop in this demo has about 2,900 medicines in nearly 3,800 batches, far too many to type in every week. And if the list is old, a customer comes for a medicine that is no longer there.

## How MediChum solves it

| Problem | What MediChum does |
|---|---|
| The stock changes every week | The shopkeeper uploads the stock file. Batches are joined and expired ones left out. |
| A wrong file could go online | The shopkeeper sees what will change before publishing, gets a warning if the list is suddenly much shorter, and can put an older list back. |
| Customers can't tell how old a list is | The date is on the first screen. After seven days the website says that the list is late. |
| Licence, pharmacist and QR code must be shown | Licence and pharmacist are on the first screen too, and there is a card with the QR code to print for the counter. |
| "How much Becosules did we buy in three years?" means going through old bills | The shopkeeper types the question. The answer comes with the bills it was taken from. |

## The shop does the weekly work itself

After the set-up, the shop needs no help with its stock. On the dashboard, the shopkeeper:

1. chooses the stock file saved from the billing software (.xlsx or .csv)
2. checks what ran out, what came back and which prices changed
3. presses "Publish this list", and customers see the new stock

![Checking a stock file before it is published: what ran out, what came back and what has another price](pictures/upload.png)

Putting an older list back, looking up a medicine or an old bill, asking the AI and printing the counter card are done in the same way. You can try the upload in the demo now. It offers a sample file, and only you see what you publish.

## What customers see

Customers can search by medicine, composition or company, in English or Hindi. They see whether a medicine is available and its printed maximum price (MRP). Quantities and purchase prices stay with the shop.

![On the left the Hindi website on a phone in night mode. On the right the card for the counter, with a QR code, the licence numbers, the holder and the pharmacist](pictures/phone-and-counter-card.png)

*The website in Hindi at night, and the card for the counter.*

## Asking the old bills

The dashboard has a chat on every page. In the demo it knows ten years of invented bills, sales, stock lists and letters.

![The chat beside the overview. It answers how much Becosules was purchased in the last three years, with a table of the purchases](pictures/ask.png)

1. The AI reads the question and decides what to look up.
2. The database does the search and adds up the numbers.
3. The AI writes a short answer, and MediChum marks any number that was not in the records.
4. The shopkeeper sees the rows below the answer and can open each bill.

The AI can only read, so a question never changes the stock. It is told to refuse questions that are not about the shop, and sends health questions to a pharmacist or a doctor.

In a test with 43 questions it answered 40 correctly the first time, and the three misses led to changes. The questions were written for this demo and only two were in Hindi, so a real shop will find harder ones.

### Use your own AI key

The demo runs on free AI models, with 5 questions a day for each visitor and about 20 for everybody together. A shop can use its own API key instead, choose the model, set how many questions a day are allowed, and pay the AI company directly. The key stays on the server. Without any key, everything except free questions still works, including the ten suggested ones.

## Get it for your pharmacy

Write to me at [ayushtiwariat9496@gmail.com](mailto:ayushtiwariat9496@gmail.com?subject=MediChum) and tell me which billing software you use and how many shops you have.

I set up each shop's version from this blueprint, and then the shop runs it. It gets:

- your shop's name, licence, pharmacist, photo and opening hours, in English and Hindi
- an upload fitted to the stock file your billing software makes
- your own bills and sales in place of the invented ones, so the AI answers about your shop
- a sign-in for you and your staff, which the open demo leaves out, and backups

For the set-up you send me the licence details, a stock file and the bills you want to ask about. We also agree then how later bills get in. After that you need me only for changes outside the dashboard, such as a new licence, another pharmacist or different billing software. Hosting and the AI company are paid separately.

A website does not by itself make a pharmacy compliant. This page relies on news reports and a scan of the order, so please read the order, or ask your drug inspector.

## Rights and credits

The source code is not in this repository, and all rights are reserved. See [LICENSE](LICENSE).

Medicine names, packs and compositions come from the [Indian Medicine Dataset](https://github.com/junioralive/Indian-Medicine-Dataset) by JuniorAlive (MIT licence). The names belong to their owners, who have nothing to do with this demo. Fonts: Plus Jakarta Sans by Tokotype and Anek Devanagari by Ek Type (SIL Open Font License 1.1).
