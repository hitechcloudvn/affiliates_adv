<p align="center"><img src="images/banner-en.png" alt="Affiliates Advanced for HostBill"></p>

# Affiliates Advanced for HostBill: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

HostBill module for affiliate clients, commission plans, vouchers and commission reports.

Download: [PowerPoint](affiliates_adv-en.pptx) · [PDF](affiliates_adv-en.pdf)

## Where affiliate work gets stuck

| Before | With this project |
| --- | --- |
| Staff open several screens for one affiliate | Plan, vouchers and commissions sit on one detail page |
| Unpaid commissions are hard to pick out | Filter by order, paid status and date range |
| Totals change from page to page | Rows are filtered and counted in SQL before paging |

## What the module offers

<img src="images/features-en.png" alt="Affiliate list; Commission plans; Vouchers; Commission report; Client dashboard; API">

## From activation to payout check

<img src="images/flow-en.png" alt="Activate → Plan → Voucher → Commission">

## Files in the package

| Part | What it does |
| --- | --- |
| class.affiliates_adv.php | Main module class |
| admin/, user/ | Controllers for staff and for clients |
| api/ | Route handlers and the route manifest |
| templates/ | Screens for admin and client area |

## Install

1. Copy the folder to includes/modules/Other/affiliates_adv/
2. Enable affiliates_adv in HostBill
3. Open ?cmd=affiliates_adv in the admin area
4. Log in as a client and open the same address

```bash
cp -r affiliates_adv <hostbill>/includes/modules/Other/

# enable it: HostBill admin, modules of type Other
# then open ?cmd=affiliates_adv as admin and as client

curl -H "Authorization: Bearer $token" \
  "https://<hostbill>/api/affiliates_adv/123/info"

curl -H "Authorization: Bearer $token" \
  "https://<hostbill>/api/affiliates_adv/123/vouchers"
```

## Good to know

- **HostBill only.** It builds on the affiliate system HostBill already has
- **Plan choice depends on HostBill.** Clients pick a plan only when HostBill allows manual selection
- **Non-commercial licence.** Commercial use needs a separate agreement with the owner

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](affiliates_adv-en.pdf)
