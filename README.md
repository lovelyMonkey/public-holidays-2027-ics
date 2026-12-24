# Public Holidays 2027 — UK & US (.ICS & JSON)

Clean, RFC 5545-compliant **`.ics`** calendar files and **`holidays-2027.json`** compiled from official [GOV.UK](https://www.gov.uk/bank-holidays) and [US OPM](https://www.opm.gov/policy-data-oversight/pay-leave/federal-holidays/) schedules for 2027.

- **Interactive UK & US tools**: [TimeOffKit](https://timeoffkit.com/)
- **2027 Break Optimizer**: [Maximize Vacation Days 2027](https://timeoffkit.com/maximize-vacation-days-2027/) · [US PTO Optimizer](https://timeoffkit.com/pto-optimizer/)
- **Printable Calendars (A4 PDF)**: [2027 Full-Year](https://timeoffkit.com/printable-calendar-2027/) · [Monthly Blank/Holiday PDF](https://timeoffkit.com/monthly-calendar-printable/)
- **UK Statutory Calculators**: [Holiday Calculator](https://timeoffkit.com/) · [12.07% Irregular Hours](https://timeoffkit.com/12-07-holiday-calculator/) · [Pro-Rata Calculator](https://timeoffkit.com/pro-rata-holiday-calculator/)

## Included Files

| Region | File | Holidays |
| --- | --- | --- |
| England & Wales | [`england-and-wales-2027.ics`](./ics/england-and-wales-2027.ics) | 8 bank holidays |
| Scotland | [`scotland-2027.ics`](./ics/scotland-2027.ics) | 9 bank holidays |
| Northern Ireland | [`northern-ireland-2027.ics`](./ics/northern-ireland-2027.ics) | 10 bank holidays |
| United States (Federal) | [`us-federal-2027.ics`](./ics/us-federal-2027.ics) | 11 federal (12 observed dates in 2027) |
| All regions (JSON) | [`holidays-2027.json`](./holidays-2027.json) | Structured dataset |

## 2027 Dates Summary

### England & Wales (8 days)
| Date | Holiday | Note |
| --- | --- | --- |
| Fri, 1 Jan 2027 | New Year's Day | — |
| Fri, 26 Mar 2027 | Good Friday | — |
| Mon, 29 Mar 2027 | Easter Monday | — |
| Mon, 3 May 2027 | Early May bank holiday | — |
| Mon, 31 May 2027 | Spring bank holiday | — |
| Mon, 30 Aug 2027 | Summer bank holiday | — |
| Mon, 27 Dec 2027 | Christmas Day | Substitute day |
| Tue, 28 Dec 2027 | Boxing Day | Substitute day |

### Scotland (9 days)
| Date | Holiday | Note |
| --- | --- | --- |
| Fri, 1 Jan 2027 | New Year's Day | — |
| Mon, 4 Jan 2027 | 2nd January | Substitute day |
| Fri, 26 Mar 2027 | Good Friday | — |
| Mon, 3 May 2027 | Early May bank holiday | — |
| Mon, 31 May 2027 | Spring bank holiday | — |
| Mon, 2 Aug 2027 | Summer bank holiday | — |
| Tue, 30 Nov 2027 | St Andrew's Day | — |
| Mon, 27 Dec 2027 | Christmas Day | Substitute day |
| Tue, 28 Dec 2027 | Boxing Day | Substitute day |

### Northern Ireland (10 days)
| Date | Holiday | Note |
| --- | --- | --- |
| Fri, 1 Jan 2027 | New Year's Day | — |
| Wed, 17 Mar 2027 | St Patrick's Day | — |
| Fri, 26 Mar 2027 | Good Friday | — |
| Mon, 29 Mar 2027 | Easter Monday | — |
| Mon, 3 May 2027 | Early May bank holiday | — |
| Mon, 31 May 2027 | Spring bank holiday | — |
| Mon, 12 Jul 2027 | Battle of the Boyne (Orangemen’s Day) | — |
| Mon, 30 Aug 2027 | Summer bank holiday | — |
| Mon, 27 Dec 2027 | Christmas Day | Substitute day |
| Tue, 28 Dec 2027 | Boxing Day | Substitute day |

### United States — Federal (11 federal / 12 observed dates in 2027)
| Date | Holiday | Note |
| --- | --- | --- |
| Fri, 1 Jan 2027 | New Year's Day | — |
| Mon, 18 Jan 2027 | Martin Luther King Jr. Day | — |
| Mon, 15 Feb 2027 | Washington's Birthday (Presidents' Day) | — |
| Mon, 31 May 2027 | Memorial Day | — |
| Fri, 18 Jun 2027 | Juneteenth National Independence Day | Observed (Sat 19 Jun) |
| Mon, 5 Jul 2027 | Independence Day | Observed (Sun 4 Jul) |
| Mon, 6 Sep 2027 | Labor Day | — |
| Mon, 11 Oct 2027 | Columbus Day | — |
| Thu, 11 Nov 2027 | Veterans Day | — |
| Thu, 25 Nov 2027 | Thanksgiving Day | — |
| Fri, 24 Dec 2027 | Christmas Day | Observed (Sat 25 Dec) |
| Fri, 31 Dec 2027 | New Year's Day 2028 | Observed (Sat 1 Jan 2028) |

## How to Import `.ics` Files

- **Google Calendar**: Settings → *Import & export* → select the `.ics` file → choose a calendar → *Import*.
- **Apple Calendar (macOS / iOS)**: Double-click or open the downloaded `.ics` file and choose the target calendar.
- **Microsoft Outlook**: Calendar → *Add calendar* → *Upload from file* → pick the `.ics` file.

## Standards & Accuracy

- All `.ics` files follow **RFC 5545** (including `DTSTART;VALUE=DATE`, exclusive `DTEND;VALUE=DATE`, text escaping, stable UIDs, and 75-octet UTF-8 line folding).
- Dates are provided for convenience and informational use; always verify against official government schedules and your employer's contract.

## License

[MIT](./LICENSE) — Data sourced from official public-sector calendars (GOV.UK & US OPM).
