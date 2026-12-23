# How an ERP really works

**ERP from the start.** From the first setup to the financial statements: setup, opening balances, purchasing, sales, inventory, accounting, manufacturing, POS and HR.

For anyone starting on an ERP, or using one without seeing the whole picture.

📄 **[Download the PDF](ERP_Guide_EN.pdf)** · [العربية](../Arabic/)


## What is an ERP

### Before and after an ERP

Each department used to keep its own file.

| Without an ERP | With an ERP |
|---|---|
| Sales types the order in Excel | One database for the whole company |
| The warehouse types it again | Each piece of data is entered once |
| Accounts type the invoice a third time | Everyone sees the same number at the same moment |
| Three versions of the truth | The system writes the accounting entries |

### The map of an ERP

A core everyone uses, then modules each company adds as it needs them.

- **Core:** Accounting, Sales, Purchasing, Inventory
- **Supporting:** Manufacturing, Point of sale, Fixed assets, Expenses
- **Human resources:** Employees, Attendance, Time off, Payroll
- **Specialised:** CRM, Marketing, Website, Helpdesk


## Setup

### Setup decides everything

Every transaction inherits its accounts, taxes and rules from the setup. Build it in this order:

1. Company, currency and fiscal year
2. Chart of accounts
3. Taxes and cost centres
4. Journals
5. Locations and warehouses
6. Customers and vendors
7. Items
8. Employees, users and access rights

### Chart of accounts

The backbone. Plan the codes before you type the first account.

- **Levels:** 1 Assets · 11 Current assets · 1101 Cash. Post only to the lowest level.
- **Account types:** Receivable, payable, bank, inventory, income, expense: the type drives the reports.
- **Control accounts:** Receivables, payables and inventory are fed only by documents, never by hand.
- **Room to grow:** Leave gaps in the codes for new branches, banks and products.

### Items

Each item card tells the system how to buy, stock, cost and sell it.

- **Type:** Stocked item, consumable or service. Only stocked items carry a value.
- **Category:** Holds the inventory, cost of sales and revenue accounts, and the costing method.
- **Units:** Buy by the carton, sell by the piece: set the conversion once.
- **Costing:** Average, FIFO or standard. Choose before the first receipt; changing later is painful.

### Journals

Every entry lives in a journal. Each journal has its own numbering and default accounts.

| | |
|---|---|
| **Sales** | Customer invoices and credit notes |
| **Purchases** | Vendor bills and refunds |
| **Bank** | One journal per bank account |
| **Cash** | Each cash box or petty cash |
| **General** | Accruals, provisions, corrections |
| **Inventory valuation** | Entries from stock moves |
| **Opening** | Opening balances, used once |

### Locations and warehouses

Every stock move goes from one location to another. That is how the system tracks quantity and value.

| | |
|---|---|
| **Warehouse** | A physical site: main store, branch, factory |
| **Internal locations** | Shelves, zones, input, output, quality |
| **Vendor and customer** | Virtual: goods come from or go to a partner |
| **Inventory loss** | Virtual: count differences and scrap |
| **Production** | Virtual: components in, finished goods out |
| **Transit** | Goods moving between warehouses |

### Customers and vendors

One partner card can be a customer, a vendor, or both.

- **Identity:** Legal name, VAT number and national address, needed on every e-invoice.
- **Terms:** Payment terms, credit limit, price list and currency.
- **Accounts:** Receivable and payable accounts, usually from the default setup.
- **Contacts:** Who orders, who approves, who receives the invoice.

### Employees, users and access

People appear twice: as employees in HR, and as users who log in.

- **Employee card:** Contract, department, job, salary, ID or iqama, bank IBAN, social insurance number.
- **Users:** One login per person; never share accounts.
- **Access rights:** The one who creates should not approve: split purchasing, receiving and paying.
- **Approvals:** Purchase limits, discount limits and journal approvals by role.

### Taxes and cost centres

Set them once on items and partners, and every document applies them by itself.

- **VAT:** Standard 15%, zero-rated and exempt codes, each with its own accounts.
- **E-invoicing:** Phase 2 integration with ZATCA, QR code and invoice XML.
- **Cost centres:** Department, branch or project on each line, for profit by segment.
- **Budgets:** Linked to accounts and cost centres for budget-versus-actual.


## Opening balances

### Opening balances

The bridge from the old system. Pick a cut-off date, then load:

1. The trial balance, account by account
2. Open customer invoices one by one, so ageing works
3. Open vendor bills one by one
4. Stock quantity and cost per item and location
5. Fixed assets with cost, accumulated depreciation and remaining life
6. Bank and cash balances

### One clearing account ties it together

Every opening upload posts against a temporary opening account.

**1. Customer, vendor and stock uploads** (Opening): Each one posts against the opening account.

| | | |
|---|---|---:|
| Dr | Receivables (by invoice) | 250,000 |
| Cr | Opening balance account | 250,000 |


> The test: when everything is loaded, the opening account is zero and the trial balance matches the old system.


## Purchasing

### The purchasing cycle

From a need in a department to paying the supplier.

**Purchase request** → **Purchase order** → **Goods receipt** → **Vendor bill** → **Payment**

- **Purchase request:** A department asks
- **Purchase order:** Approved and sent
- **Goods receipt:** Warehouse confirms
- **Vendor bill:** Accounts match it
- **Payment:** Treasury pays

> Three-way match: the order, the receipt and the bill must agree on quantity and price before payment.

### Purchasing, with numbers

We buy 20 laptops at SAR 60 each. VAT 15%.

**1. Goods receipt** (Inventory): Stock goes up. The bill has not arrived yet.

| | | |
|---|---|---:|
| Dr | Inventory | 1,200 |
| Cr | Received, not invoiced | 1,200 |

**2. Vendor bill** (Purchasing / Accounting): The bill clears the temporary account. Payment then clears the vendor.

| | | |
|---|---|---:|
| Dr | Received, not invoiced | 1,200 |
| Dr | Input VAT | 180 |
| Cr | Payables | 1,380 |



## Sales

### The sales cycle

From a customer's request to the cash in the bank.

**Quotation** → **Sales order** → **Delivery** → **Invoice** → **Receipt**

- **Quotation:** Prices and terms
- **Sales order:** Credit limit checked
- **Delivery:** Stock goes out
- **Invoice:** E-invoice with QR
- **Receipt:** Customer pays

> Returns run the same path backwards: a return receipt, then a credit note.

### Sales, with numbers

We sell 10 laptops at SAR 100 each. Each cost SAR 60. VAT 15%.

**1. Delivery** (Inventory): Stock goes down by 10 units.

| | | |
|---|---|---:|
| Dr | Cost of sales | 600 |
| Cr | Inventory | 600 |

**2. Customer invoice, then receipt** (Sales / Accounting): The customer owes 1,150, then pays it.

| | | |
|---|---|---:|
| Dr | Receivables | 1,150 |
| Cr | Revenue | 1,000 |
| Cr | Output VAT | 150 |


### What one sale changed

Documents from three departments, no manual journal.

- **−10** units in stock
- **+400** gross profit
- **150** VAT to pay
- **+1,150** cash after receipt


## Inventory

### Inside the warehouse

Moves between your own locations change where stock is, not its value.

- **Transfers:** Between warehouses or locations. No profit effect.
- **Stock count:** Count, compare, adjust. Differences go to inventory loss.
- **Landed costs:** Freight and customs added to the cost of the items.
- **Reordering:** Minimum and maximum per item trigger purchase orders.


## Accounting

### The accountant's daily work

Most entries arrive from documents. The accountant reviews, matches and completes.

- **Manual journals:** Only for what has no document: accruals, provisions, corrections.
- **Bank reconciliation:** Match each statement line to a payment or receipt.
- **Matching:** Allocate each payment to the invoices it settles.
- **Review and lock:** Entries move from draft to posted; closed months are locked.

### Month-end close, in order

1. All documents of the month posted
2. Inventory cost adjustment and depreciation run
3. Each subledger agrees with its control account
4. Accruals, prepayments and provisions booked
5. Banks, VAT and received-not-invoiced reconciled
6. Period locked

### The reports

All of them read the same posted entries, so they always agree.

- **Trial balance:** Every account, debit equals credit.
- **Balance sheet:** What the company owns and owes.
- **Profit and loss:** Revenue, costs and profit for the period.
- **Ageing reports:** Who owes us, and whom we owe, by age.


## Supporting modules

### Manufacturing

A bill of materials says what goes into one finished unit.

**1. Manufacturing order** (Manufacturing): Components are consumed, finished goods come out.

| | | |
|---|---|---:|
| Dr | Work in progress | 4,000 |
| Cr | Raw materials | 4,000 |

**2. Production finished** (Inventory): Labour and overhead added, the batch moves to finished goods.

| | | |
|---|---|---:|
| Dr | Finished goods | 4,600 |
| Cr | Work in progress | 4,600 |


### Point of sale, assets and expenses

Each one feeds the same ledger.

- **Point of sale:** Shop sessions with cash control; closing posts one summary entry and simplified e-invoices.
- **Fixed assets:** Asset card from the vendor bill; monthly depreciation run; disposal.
- **Expenses:** Employee claims, approval, then reimbursement or payroll deduction.
- **Projects:** Timesheets and costs collected per project for profitability.


## Human resources

### From hiring to time off

HR keeps the people data that payroll will use.

- **Employees:** Contracts, departments, jobs and documents.
- **Attendance:** Fingerprint or app check-in; lateness and overtime.
- **Time off:** Leave types, monthly accrual, balances and approvals.
- **Loans:** Advances and their monthly deductions.

### Payroll

Salary structure: basic, housing and transport, plus overtime, deductions and loans.

**1. Monthly payroll** (Payroll): One run calculates every payslip and posts one entry.

| | | |
|---|---|---:|
| Dr | Salaries and allowances | 100,000 |
| Cr | Salaries payable | 91,000 |
| Cr | Social insurance payable | 9,000 |


> Also every month: the employer's social insurance share, the end-of-service provision, and the WPS bank file for payment.


## Specialised modules

### When the company grows

Add them when the business needs them. Each one sends its results to the core.

- **CRM:** Leads become opportunities, then quotations in Sales.
- **Marketing:** Email campaigns and events, linked to the CRM.
- **Website and online store:** Online orders arrive as sales orders.
- **Helpdesk:** Customer tickets, response times and service follow-up.


## Putting it together

### How a company goes live

1. Map the real processes first
2. Design the chart of accounts and the codes
3. Set up master data
4. Load the opening balances
5. Test every cycle with real cases
6. Train each user on their own screens
7. Go live on the first day of a month
8. Review the first month-end close closely

### The mistakes that cost the most

1. Copying the old chart of accounts without a plan
2. Loading customer totals instead of open invoices
3. Manual journals on receivables, payables or inventory
4. Receiving goods without a purchase order
5. Leaving closed months open
6. One shared login for the whole team

### Same ideas, four names

Every system follows these steps. Only the names change.

| Area | Odoo 20 | Dynamics 365 Business Central | SAP S/4HANA | Oracle Fusion Cloud ERP |
|---|---|---|---|---|
| **Accounting** | Accounting | Finance | FI / CO | Financials |
| **Sales** | Sales | Sales | SD | Order Management |
| **Purchasing** | Purchase | Purchasing | MM Purchasing | Procurement |
| **Inventory** | Inventory | Inventory | MM / EWM | Inventory Management |
| **Manufacturing** | Manufacturing | Manufacturing | PP | Manufacturing |
| **Point of sale** | Point of Sale | Partner apps / LS Central | SAP Retail / partners | Oracle Retail / partners |
| **Fixed assets** | Accounting: Assets | Fixed Assets | FI-AA | Assets |
| **HR and payroll** | Employees, Attendances, Time Off, Payroll | Employees + partner payroll | SuccessFactors | Oracle HCM |
| **CRM** | CRM | Dynamics 365 Sales | SAP Sales Cloud | Oracle CX Sales |
| **Posting map** | Product category accounts | Posting groups | Account determination | Subledger Accounting |


---

Step-by-step guide for each system: [main page](../../)

Ahmed Hamdy, Finance Manager · [LinkedIn](https://www.linkedin.com/in/ahmedhamdyismail) · Licence: [CC BY 4.0](../../LICENSE)
