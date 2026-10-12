Read this page only if your site used TaxJar with ERPNext version 15. A new site does not need these steps.

### Requirements

- Frappe Framework 16.50.0 or later.
- ERPNext 16.50.0 or later.
- TaxJar Integration, the `version-16` branch.

### Upgrade the site

1. Switch Frappe, ERPNext and TaxJar Integration to the `version-16` branch:

```bash
bench switch-to-branch version-16 frappe erpnext taxjar_integration --upgrade
```

2. Run `bench version`. Make sure that `frappe` and `erpnext` show 16.50.0 or later.
3. Run the migrate in your bench folder:

```bash
bench --site <site-name> migrate
```

### What `bench migrate` changes

The migrate runs the upgrade patches one time. The patches do not change a record that already has data of this version.

| Version 15 data | After the upgrade |
|---|---|
| A customer with **Exempt From Sales Tax** set | The **Exemption Type** is **Other**. The exempt regions are all US states and Canadian provinces. |
| A quotation, sales order or sales invoice with **Exempt From Sales Tax** set | **Is transaction exempt from sales tax?** is set, with the reason **Other**. |
| Nexus rows with no company | The upgrade deletes them. The guided setup gets the nexus again for each company. |
| Invoices submitted before the upgrade | The status is **Excluded**, with the reason "Submitted before upgrade, not yet checked". |
| The **Taxable Amount** column on Sales Invoice Item | The upgrade deletes it. No code read it. |
| **Show Detailed TaxJar Tax Breakdown** in Print Settings | The upgrade deletes it. The US Sales Tax Invoice print format always shows the jurisdiction table when TaxJar charged tax. |

### Steps after the migrate

1. Open **TaxJar Setup** and complete all six steps again.
2. In the Connect step, set **API Mode** to **Live**.
3. Click **Activate**.

When you click **Activate**, the app does two things in the background:

- It sends to TaxJar each customer exemption that version 15 did not send.
- It starts the invoice check, if invoices from before the upgrade wait for it.

> **Note:** The upgrade makes each exempt customer exempt in all regions. If a customer is exempt only in some states, change its regions.

### Check the invoices from before the upgrade

Version 15 sent invoices to TaxJar, but it did not record this on the invoice. The invoice check asks TaxJar which of these invoices it holds. Then it sets the correct status on each invoice.

1. Open **TaxJar API Settings**.
2. Click the **Migration** tab.
3. Click **Run check**. You can leave the page while the check runs.
4. Read the **Companies** table. Each company has a result: **All found**, **Needs review**, **Not checked**, **Failed**, **No credential** or **Sandbox mode**.
5. For a company with **Needs review**, click **Show not found** or **Show stale** below the table.

The check always uses the live TaxJar account. It uses two API calls for each month of invoices, for each company.

| Invoice | TaxJar | New status |
|---|---|---|
| Submitted | Holds it | **Synced** |
| Submitted | Does not hold it | **Excluded**, with the reason "Not found in TaxJar, submitted before upgrade" |
| Cancelled | Still holds it | **Failed** |

> **Important:** The **Sync to TaxJar** button does not show on an invoice that the check did not answer. This stops the app from sending an invoice that version 15 already sent. Run the check first.

### Changes for developers

Update your custom scripts, reports and print formats if they use these field names:

| DocType | Old field name | New field name |
|---|---|---|
| Item | `product_tax_category` | `taxjar_product_tax_category` |
| Sales Invoice Item | `product_tax_category` | `taxjar_product_tax_category` |
| Sales Invoice Item | `tax_collectable` | `taxjar_tax_collectable` |
| Sales Invoice Item | `taxable_amount` | Removed |
| Print Settings | `taxjar_show_tax_breakdown` | Removed |
| Customer | `exempt_from_sales_tax` (ERPNext field) | The app does not read it. Use `taxjar_exemption_type` and `taxjar_exempt_regions`. |

The migrate copies the data from the old fields to the new fields.
