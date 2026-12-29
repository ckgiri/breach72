# Breach72: how to report a data breach in India

Customer data leaked? Here is who you must tell in India, and how fast. It covers CERT-In and the DPDP Act, with templates to copy.

| Tell | How fast | Since when |
|---|---|---|
| CERT-In, the government's cyber security team | 6 hours after you notice | Already the law |
| The people whose data leaked | As soon as you can | 13 May 2027 |
| Data Protection Board, short report | As soon as you can | 13 May 2027 |
| Data Protection Board, full report | 72 hours after you know | 13 May 2027 |

The last three come from the DPDP Act, India's data protection law. Its Rules say "without delay" for the people and the short report, and give no number of hours.

The clock does not stop at night, on Sundays or on holidays.

*I am sharing general information here, not legal advice. No lawyer has checked it. Dates last checked on 29 December 2026.*

## If it just happened

1. Write down the time you noticed it, and the time you knew personal data was involved.
2. Stop the leak. Close the folder, change the password, take the computer offline.
3. Keep the logs, emails and screenshots. You will need them later.
4. Tell CERT-In: incident@cert-in.org.in or 1800-11-4949. They have a [form](https://www.cert-in.org.in/PDF/certinirform.pdf). Send what you know now, and the rest later.
5. Call your IT person and a lawyer.

Then copy the [breach notes](templates/breach-notes.md) and write down everything you do, with the time.

## What to send

Copy a template and fill in the [brackets]. If you don't know something yet, write "not known yet".

| When | Template |
|---|---|
| Same day | [Message to the people affected](templates/message-to-people.md) |
| Same day | [Short report to the Board](templates/first-report-to-the-board.md) |
| Within 72 hours | [Full report to the Board](templates/full-report-to-the-board.md) |
| If 72 hours is not enough | [Ask the Board for more time](templates/ask-for-more-time.md) |

"Same day" is my suggestion. The Rules only say "without delay".

These are not official forms. If the Board publishes one, use that.

You can also read a [filled-in example](examples/marigold-books.md) from a made-up bookshop.

## An example with times

On Tuesday at 8:45, your developer sees strange downloads. At 9:30 you find out that customer names were in those files.

- CERT-In has to know by 14:45 the same day.
- Customers and the Board should hear from you that day too.
- The full report is due on Friday at 9:30.

## Does it count as a breach?

Usually yes. All of these count:

- Someone broke into your customer database.
- You sent a customer list to the wrong person.
- Ransomware locked your customer files.
- You deleted customer records by mistake and have no backup.
- An employee opened a customer's file without a work reason.

A stolen laptop with customer data on it very likely counts too.

If your website was down but nobody touched any data, the DPDP Act probably does not apply. CERT-In may still want a report, because attacks on websites are on its list.

There is no minimum size. Ten customers count as well.

## Mistakes to avoid

- **Waiting for all the facts.** Send the short report now. Details go in the full one.
- **Starting the clock late.** The 72 hours start when you know about the breach, not when you finish looking into it.
- **Saying "your data is safe" too soon.** Only say it if you have checked.
- **Attaching the leaked data.** Describe it instead.
- **Pointing at a supplier.** If they handled the data for you, you still have to report.

## Get ready before it happens

- [ ] Decide who is in charge and who writes the reports.
- [ ] Save the CERT-In contact on your phone.
- [ ] Make a list of the customer data you keep, and where it is.
- [ ] Ask your suppliers to tell you about a leak the same day.
- [ ] Put your company name and contact in the templates.
- [ ] Delete old data you don't need.

## Questions

**Do I have to tell the Board today?**
Not yet. That part starts on 13 May 2027, 18 months after the Rules came out. The Rules are dated 13 November 2025 but were signed a day later, so ask a lawyer if one day matters to you.

**What if I don't report?**
From May 2027, the fine can go up to ₹200 crore. Not protecting the data properly can cost up to ₹250 crore. Those are the maximum amounts.

**Where do I send the report to the Board?**
There is no form or address yet. The Board has a page on [reporting a data breach](https://dpbi.gov.in/reporting-data-breach/), so look there first.

**Do I have to tell people if the risk is small?**
The Rules say yes, for any breach. The Board's page says to tell them "if the breach poses a risk". The Rules are stricter, so follow them.

**When do I "know" about a breach?**
The Rules don't say. To be safe, count from when you had good reason to think personal data was involved.

**I run a very small business. Do I have to do this?**
Yes. The Rules on breaches have no exception for small businesses.

**The data was encrypted. Do I still report?**
The Rules have no exception for that. Say in your report that it was encrypted, and ask a lawyer.

**Are there other rules?**
Yes, for some businesses. Banks, insurers and stock market firms have their own 6-hour rules, and customers in Europe bring in the GDPR. The links are [below](#if-you-are-a-bank-insurer-or-stock-market-firm).

**A company leaked my data. What now?**
Read [What is DPDP?](https://github.com/ckgiri/what-is-dpdp). It explains your rights.

## References

### The law

- [DPDP Rules, 2025](https://www.meity.gov.in/static/uploads/2025/11/53450e6e5dc0bfa85ebd78686cadad39.pdf): see Rule 7. English starts on page 24.
- [Corrections to the Rules](https://dpbi.gov.in/wp-content/uploads/2026/11/3c7ebbae0e5456f493f486e6845df86b.pdf), December 2025. Rule 7 did not change.
- [DPDP Act, 2023](https://www.meity.gov.in/static/uploads/2024/06/2bf1f0e9f04e6fb4f8fef35e82c42aa5.pdf): see sections 2(u) and 8, and the fines at the end.
- [Start dates of the Act](https://www.meity.gov.in/static/uploads/2025/11/c56ceae6c383460ca69577428d36828b.pdf), the official notice.
- [Government summary of the Act and Rules](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc20251117695301.pdf), the easiest one to read.
- [Reporting a data breach](https://dpbi.gov.in/reporting-data-breach/), general steps from the Data Protection Board.

### The 6-hour rule

- [CERT-In Directions, 2022](https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf): the rule itself. The list of incidents is in Annexure I.
- [CERT-In questions and answers](https://www.cert-in.org.in/PDF/FAQs_on_CyberSecurityDirections_May2022.pdf): question 30 says you can send missing details later.
- [CERT-In report form](https://www.cert-in.org.in/PDF/certinirform.pdf)

### Explained by others

These are not official, so check them against the law.

- [Rule 7 explained](https://www.taxmann.com/post/blog/personal-data-breach-intimation-rule-7-dpdp), by Taxmann.
- [Rule 7, text and meaning](https://www.dpdpa.com/dpdparules/rule7.html), by DPDPA.com.
- [The CERT-In rule explained](https://trilegal.com/knowledge-repository/2022-cert-in-directions-on-reporting-cyber-incidents/), by the law firm Trilegal.

### If you are a bank, insurer or stock market firm

- [All three compared](https://atblegal.com/blog/india-sector-cyber-incident-reporting/), by ATB Legal.
- [Banks: the RBI rules of July 2026](https://kpmg.com/in/en/insights/2026/09/rbis-technology-focused-master-directions-issued-on-31-july-2026.html), by KPMG.
- [Insurers: the IRDAI rules](https://www.deloitte.com/in/en/services/consulting/services/risk-regulatory-forensic/irdai-tightens-cyber-net.html), by Deloitte.
- [Stock market firms: reporting to SEBI](https://www.outlookmoney.com/invest/sebi-fire-format-cyber-incident-reporting-portal), by Outlook Money.

### If you have customers in Europe

- GDPR [Article 33](https://gdpr-info.eu/art-33-gdpr/) (telling the authority) and [Article 34](https://gdpr-info.eu/art-34-gdpr/) (telling people).
- [Example breaches, and who to tell in each case](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-012021-examples-regarding-personal-data-breach_en), from the European Data Protection Board.

### If ransomware locked your files

- [No More Ransom](https://www.nomoreransom.org/) has free tools that can unlock some of them.

I also keep a [DPDP checklist](https://github.com/ckgiri/dpdp-checklist) for businesses and a [list of DPDP links](https://github.com/ckgiri/awesome-dpdp).

Found a mistake or an old date? [Tell me](https://github.com/ckgiri/breach72/issues). Please don't post details of a real breach. [MIT license](LICENSE), so use the templates however you like.
