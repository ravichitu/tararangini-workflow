# Tarangini Tally Workspace Specification

**Status:** Proposed specification for one existing TallyPrime company. Tally is the accounting record for this company and controls its final voucher numbers. Tarangini provides a separate workspace for viewing Tally records, preparing transactions, posting approved entries and sharing documents.

## 1. Workspace and screens

Show the verified Tally company name and GSTIN wherever users can post or export. The Tally tab has its own permissions, ledger and item lists, transactions, drafts, reports, import queue and audit history. Keep those records outside the existing Tarangini companies and their combined reports. Validate the configured company identity at every write, even if another company is open in Tally.

| Screen | First release requirements |
| --- | --- |
| Dashboard | Sales for the period, money received, money paid, receivables, overdue invoices, supplier payables, and sync issues. Show the last confirmed refresh. |
| Day Book and All Transactions | Search by date, voucher type, party, number, narration or reference. Open vouchers recorded in either app. Distinguish confirmed, optional, cancelled and pending entries. Include filters for financial year and posting status. |
| Sales and Purchase Registers | Review invoices, returns, credit and debit notes and status. Open ledger and document details. Link orders, delivery notes, goods receipt notes and invoices where Tally provides the reference. |
| Receipts | Record incoming amounts, print a receipt, open the Receipt Register and start a bulk receipt import. Support part settlement, one receipt against several bills, advances and on-account amounts. |
| Payments | Record supplier payments and expense payments, print payment advice, open the Payment Register and start a bulk payment import. Support allocations to several bills, advances and on-account amounts. |
| Receivables and Payables | Show bill references, original and outstanding amounts, due dates, ageing, and allocated or unallocated amounts. Where the company uses only party balances, show the ledger balance. |
| Quotations and Proforma | Create, preview, share and convert to a linked sales invoice. Verify optional Tally document mappings before posting. Keep optional documents out of posted sales and receivables. |
| Import History | Keep batch progress, source file names, submitted and confirmed totals, row outcomes, and an error report with source file, sheet, row and reason. |

Use one permission-checked preview and PDF layout for desktop web, mobile web and the desktop app. Support invoice, quotation, proforma, receipt and payment advice PDFs. Mark drafts clearly and show the final number after Tally confirms it. Offer native PDF file sharing where the device supports it, with download for manual attachment on other browsers.

The **New Transaction** menu covers sales, purchases, receipts, payments, credit notes, debit notes, sales and purchase returns, journals, contra, sales and purchase orders, delivery notes and stock vouchers. Enable each write form after its Tally mapping passes tests. Inventory, payroll, custom vouchers and other active types should be discoverable in the Day Book where the installed version exposes them. Confirm their fields and accounting treatment before enabling their creation.

References for Tally behavior: [Accounting reports](https://help.tallysolutions.com/accounting-in-tally-prime/) · [Receipt vouchers](https://help.tallysolutions.com/record-receipt-transactions/) · [Payment vouchers](https://help.tallysolutions.com/record-payment-transactions/) · [Payment advice](https://help.tallysolutions.com/payment-advice/)

## 2. Bulk receipts and payments

Put **Download Sample Excel**, **Upload Excel** and **Import History** in both registers. A single import may contain receipts and payments together and accept multiple workbooks in one upload session. Also offer a clean blank template when the uploader is built. The version 1 sample uses fictional data and demonstrates partial settlement, split allocation, advance or on-account handling, a supplier payment and a cash expense.

### Workbook format

| Sheet | Columns |
| --- | --- |
| Receipts and Payments | External ID · Voucher Date · Party or Account Ledger · Cash or Bank Ledger · Amount INR · Mode · Instrument Reference · Instrument Date · Allocation Mode · Narration |
| Allocations | Voucher Kind · External ID · Reference Type · Bill or Advance Reference · Amount INR |
| START.HERE | Template version and instructions. |

Headers are on row 5 and entries start on row 6 on each data sheet. Keep the headers and remove the sample records on all data sheets. Enter dates as YYYY-MM-DD, amounts as positive numeric INR values with at most two decimal places, and references as text to preserve leading zeroes. Each receipt or payment has one stable External ID and one party or account ledger in this template. The file carries neither the target company selection nor a Tally voucher number. The user confirms the configured company in the import screen.

Use the allocation sheet when **Allocation Mode** is **Bill-wise**. Link allocation rows by **Voucher Kind** (Receipt or Payment) and **External ID**. The template accepts **Against Ref**, **Advance** and **New Ref**. Use **Against Ref** to settle an existing bill or advance. Map **Advance** and **New Ref** according to the company's enabled Tally settings. The allocation rows must total the full voucher amount. For **On Account**, leave allocations empty. The posting adapter handles a direct expense or income ledger entry without a bill reference according to that ledger's configuration. Multi-ledger postings, split bank allocations, deductions including TDS, and foreign currency need an extended layout or individual forms with the relevant fields. [Bill allocation in TallyPrime](https://help.tallysolutions.com/allocate-bills-for-payments-or-receipts/) · [Outstanding reference types](https://help.tallysolutions.com/receivables-payables-tracking-methods/)

### Upload, review and progress

1. Upload one or more workbooks into one batch. Stream or stage the files and validate in the background. Persist progress so closing the browser or restarting the app leaves a resumable batch.
2. Show the target company, date range, voucher counts and separate receipt/payment totals by cash or bank ledger before posting. Validate template version, dates, amounts, company-specific ledgers, allowed modes, optional and required instrument details, allocation sums, available bill balances, open periods, and duplicate IDs. Recheck changing Tally data at posting time.
3. Report each problem with a file, sheet, row, External ID and action to fix it. One invalid allocation blocks the entire related voucher. Let authorized staff fix and revalidate errors or explicitly approve posting the valid vouchers.
4. Post through a durable background queue in controlled groups. Show counts for queued, confirmed, failed, skipped duplicate and needs verification. Give each confirmed row its Tally voucher number. Pause stops sending new entries and leaves confirmed entries accounted for.
5. Use the company, voucher kind and External ID to identify retries. An identical confirmed entry is skipped. A changed copy of a confirmed entry goes to review. If Tally may have saved a voucher before a timeout, reconcile against its stable reference and data before sending it again. Reuploads and corrected files must never repost successful entries.
6. Export the batch outcome and an error workbook. Let staff retry eligible failed entries while preserving their External IDs. Keep the upload and posting users, timestamps, approved counts and amounts, and Tally confirmation in the audit trail.

**Volume requirement:** A single user action should submit all selected entries with no arbitrary voucher count cap per batch. Excel permits 1,048,576 rows per worksheet including headings. Accept multiple workbooks in the same batch, process them in smaller internal groups, and display storage and file limits at upload. Each staged workbook must be confirmed and no rows may be silently dropped. [Microsoft Excel limits](https://support.microsoft.com/en-us/excel/excel-specifications-and-limits) · [TallyPrime Excel import and exception handling](https://help.tallysolutions.com/getting-started-with-importing-data-into-tallyprime/)

## 3. Posting and number protection

- Use a temporary Tarangini reference while editing or waiting for sync. For a verified automatic series, Tally assigns the number. Verify the saved voucher ID, number, amount and applicable allocations by reading it back before treating it as confirmed.
- Verify each voucher type, series, prefix and financial year on a restored test copy. Hold any posting that could renumber existing vouchers, duplicate a number, or affect a locked period. The connector has no authority to change existing Tally numbering settings. For a manual or unsafe series, enable posting only after the owner approves a rule proven on the test copy.
- Use a private connection from the Tarangini server or a local connector to Tally. The browser and phone use the authenticated Tarangini interface. Preview and distinguish confirmed and pending values when Tally is offline.
- Treat receipt and payment uploads as accounting entries for money already recorded by the user or evidenced in their records. Executing a transfer or connecting directly to a bank is a separate feature.

References: [Tally voucher numbering](https://help.tallysolutions.com/use-voucher-numbering-methods/) · [Tally XML integration](https://help.tallysolutions.com/xml-integration/)

## 4. Additional Tally features to plan

| Priority | Spec gap | Scope to add |
| --- | --- | --- |
| High | Bank and cash controls | Cash Book, Bank Book and bank reconciliation. Add a separate statement import for supported formats, matched and unmatched rows, and review of suggested vouchers. Detect overlap with a manual or bulk voucher import. [Bank reconciliation](https://help.tallysolutions.com/auto-bank-reconciliation/) |
| High | Accounts and financial reports | Party ledger statements, ledger drilldowns, Trial Balance, Profit & Loss, Balance Sheet and Cash Flow. Compare totals with Tally for the same period and filters. [Accounting reports](https://help.tallysolutions.com/accounting-in-tally-prime/) |
| Next | Inventory and fulfilment | Stock by item, godown and batch where used, order balances, receipt and delivery notes, and returns or rejections. A goods Receipt Note tracks stock and is distinct from a money Receipt Voucher. [Stock Summary](https://help.tallysolutions.com/track-your-inventory-stock-summary-tally/) · [Goods Receipt Notes](https://help.tallysolutions.com/receipt-notes/) |
| If used | GST and statutory work | GST registers, GSTR-1, GSTR-2B reconciliation, GSTR-3B, e-invoice IRN and e-way bill status where available. Start with display and links to exceptions. Handle statutory processing in Tally. Map TDS/TCS only where used. [GSTR-2B reconciliation](https://help.tallysolutions.com/gstr-2b-reconciliation/) · [Tally e-invoice and IRN](https://help.tallysolutions.com/generate-irn-print-qr-code/) |
| If used | Company-specific controls | Cost centre allocation, voucher classes, custom fields, audit history and corrections, for the features actually enabled in this company. [Accounting setup](https://help.tallysolutions.com/accounting-in-tally-prime/) · [Tally Edit Log](https://help.tallysolutions.com/view-edit-log-summary/) |

## 5. Rollout and acceptance

1. **Read first.** Confirm the installed TallyPrime version, company identifier, bill-wise setup, enabled voucher types, numbering settings and active financial years. Reconcile Day Book, sales, receipts, payments, receivables and payables against Tally. Verify preview and PDF actions on desktop and mobile.
2. **Post only on a restored copy at first.** Compare existing voucher numbers and prefixes by stable voucher ID before and after concurrent entry in both apps, backdated validation and timeout/retry. Verify clean results and correct remaining balances for full, partial, split and advance allocations.
3. **Exercise large imports.** Test a mixed batch across multiple files, browser closure, process restart, invalid allocation, duplicate IDs, a payment recorded separately in Tally, and a dropped connection after Tally saves a voucher. Reconcile all accepted, skipped, failed and uncertain counts and amounts with the source batch and Tally.
4. **Expand after verification.** Enable one company and the verified invoice, receipt and payment types. Roll out additional reports and voucher types after matching their totals and confirming that the Tally workspace has no effect on other Tarangini companies.
