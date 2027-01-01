# MediChum

MediChum is a website and an AI assistant for pharmacies in Uttar Pradesh, India. Customers see which medicines a shop has this week. The shopkeeper publishes that list with one upload, and asks the AI about stock, purchases and years of old bills.

**[See the website](https://medichum.vercel.app)** or **[try the dashboard with the AI](https://medichum.vercel.app/dashboard)**. Both are open to everyone, without an account. To get it for your own pharmacy, [write to me](#get-it-for-your-pharmacy).

![The website: a search for medicines, a pill box that shows how many days the list is still good for, and cards with opening hours, licence, pharmacist and stock date](pictures/website.png)

*MediChum as you see it here is the blueprint for a real shop's version. The shop, people, licences and figures are invented, and most of the medicine names are real.*

## A problem for pharmacies all over Uttar Pradesh

In October 2026 the state's drug administration told every retail pharmacy in Uttar Pradesh to have a public website ([GKToday](https://www.gktoday.in/uttar-pradesh-orders-online-disclosure-by-pharmacies/), and [Aaj Tak](https://www.aajtak.in/uttar-pradesh/story/uttar-pradesh-fsda-pharmacy-transparency-pricing-website-ntc-dhrj-rpti-2662219-2026-10-05) in Hindi). Amar Ujala put their number at more than one lakh (100,000) in 2022. Each one has to show:

- its licence number, the licence holder and the address
- the pharmacist's name, registration number and photo
- its medicine stock, updated every week
- the web address and a QR code at the counter

Inspectors are already checking. In December 2026, Amar Ujala reported notices to [52 medical stores in Amroha](https://www.amarujala.com/uttar-pradesh/amroha/action-will-be-taken-against-45-medical-store-operators-for-failing-to-display-qr-codes-at-hospital-pharmacies-jpnagar-news-c-284-1-jpn1023-179802-2026-12-11) and [32 in Rampur](https://www.amarujala.com/uttar-pradesh/rampur/notices-issued-to-32-medical-store-operators-for-failing-to-display-qr-codes-rampur-news-c-282-1-rmp1027-187533-2026-12-22) that had no QR code.

A licence page is made once. The stock has to be right every week, and the sample shop in MediChum has about 2,900 medicines in nearly 3,800 batches. Nobody can type that in every Monday.

## What MediChum does about it

| A pharmacy has to | Feature |
|---|---|
| Show its licence and pharmacist | Both are on the first screen, with the address, opening hours and copies of the certificates. |
| Put its stock online every week | The shopkeeper uploads the stock file from the billing software. Batches are joined and expired ones left out. |
| Avoid publishing a wrong list | The dashboard shows what will change and warns if the list is suddenly much shorter. An older list can be put back. |
| Keep the list fresh | Customers see its date. After seven days the website says that the list is late. |
| Put a QR code on the counter | There is a card to print, with the QR code, the licence and the pharmacist. |
| Reach all its customers | The website is in English and Hindi, forgives small spelling mistakes, and has a plain page for old phones. |
| Know what to order | The dashboard counts what is out of stock, running low or about to expire. |
| Find things in old bills | **The AI answers questions from the shop's own records.** |

## The AI: ask your own records

What did we pay last time, and who supplied it? The answer is in the bills, if somebody has the time to go through them. In MediChum the shopkeeper types the question, and the AI looks it up in the shop's purchases, sales, stock lists, letters and fridge logs. The chat is on every page of the dashboard.

![The chat beside the overview. It answers how much Becosules was purchased in the last three years, with a table of the purchases](pictures/ask.png)

| You can ask | The AI finds |
|---|---|
| How much Becosules did we purchase in the last 3 years? | The packs, the amount paid and every bill behind them |
| Which supplier did we buy from most this year? | The suppliers in order, with the amounts |
| What is running low? What expires next month? | The medicines and how many packs are left |
| How has the MRP of Dolo 650 changed since 2017? | The price year by year |
| When did the fridge fail, and what did we do? | The fridge log and the letters about it, even if they use other words |

This is how it gets to an answer, a method known as retrieval-augmented generation (RAG):

1. The AI reads the question and chooses what to look up.
2. The database adds up the numbers. Letters and logs are searched by their words and by their meaning.
3. The AI writes a short answer from what was found. MediChum compares every number in it with the records and marks any that is not there.
4. The shopkeeper sees the rows below the answer and can open the bills and papers.

The AI can only read, so a question never changes the stock. It is told to refuse questions that are not about the shop, and it sends health questions to a pharmacist or a doctor.

The AI was tested on ten years of invented records with 2,606 purchase bills. It answered 40 of 43 questions correctly the first time, and the three misses led to changes. In another 150 searches, the right paper was among the first eight results nine times out of ten. The questions were written for these records and only two of the 43 were in Hindi, so a real shop will find harder ones.

### Use your own AI key

The AI in the open dashboard runs on free models, with 5 questions a day for each visitor and about 20 for everybody together. A shop can use its own API key instead, choose the model, set how many questions a day are allowed, and pay the AI company directly. The key stays on the server. Without any key, everything except free questions still works, including the ten suggested ones.

## The shop does the weekly work itself

After the set-up, the shop needs no help with its stock. On the dashboard, the shopkeeper:

1. chooses the stock file saved from the billing software (.xlsx or .csv)
2. checks what ran out, what came back and which prices changed
3. presses "Publish this list", and customers see the new stock

![Checking a stock file before it is published: what ran out, what came back and what has another price](pictures/upload.png)

You can try the upload in MediChum now. It offers a sample file, and only you see what you publish.

## What customers see

Customers can search by medicine, composition or company. They see whether a medicine is available and its printed maximum price (MRP). Quantities and purchase prices stay with the shop.

![On the left the Hindi website on a phone in night mode. On the right the card for the counter, with a QR code, the licence numbers, the holder and the pharmacist](pictures/phone-and-counter-card.png)

*The website in Hindi at night, and the card for the counter.*

## Get it for your pharmacy

Write to me at [ayushtiwariat9496@gmail.com](mailto:ayushtiwariat9496@gmail.com?subject=MediChum) and tell me where your pharmacy is, which billing software you use and how many shops you have.

I set up each shop's version from this blueprint, and then the shop runs it. It gets:

- your shop's name, licence, pharmacist, photo and opening hours, in English and Hindi
- an upload fitted to the stock file your billing software makes
- your own bills and sales in place of the invented ones, so the AI answers about your shop
- a sign-in for you and your staff, which the open website leaves out, and backups

For the set-up you send me the licence details, a stock file and the bills you want to ask about. We also agree then how later bills get in. After that you need me only for changes outside the dashboard, such as a new licence, another pharmacist or different billing software. Hosting and the AI company are paid separately.

A website does not by itself make a pharmacy compliant. This page relies on news reports and a scan of the order, so please read the order, or ask your drug inspector.

## Rights and credits

The source code is not in this repository, and all rights are reserved. See [LICENSE](LICENSE).

Medicine names, packs and compositions come from the [Indian Medicine Dataset](https://github.com/junioralive/Indian-Medicine-Dataset) by JuniorAlive (MIT licence). The names belong to their owners, who have nothing to do with MediChum. Fonts: Plus Jakarta Sans by Tokotype and Anek Devanagari by Ek Type (SIL Open Font License 1.1).
