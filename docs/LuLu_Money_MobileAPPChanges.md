# LuLu Money – MENA Digital Customer Experience & Product Enhancement

> **Project Backbone / Master Product Brief**  
> **Purpose:** Establish the scope, objectives, product principles, proposed enhancements, and delivery expectations for the LuLu Money MENA customer-experience prototype.  
> **Primary deliverable:** An interactive, self-contained HTML prototype demonstrating the proposed improvements.

---

## 1. Project purpose

This document is the foundation for the LuLu Money digital customer-experience and product-enhancement project across the **Middle East and North Africa (MENA)** region.

It will guide the analysis, design decisions, prototype development, and subsequent refinement of proposed customer-facing improvements. It is intended to be used as project context when executing the work with an AI coding or design assistant, or when briefing a product-design and development team.

The project is part of a senior-level hiring assessment. The prototype will be presented to LuLu Money senior management, including the Chief of Money. It should demonstrate practical product thinking, customer-centric innovation, and the ability to translate observed customer problems into tangible product improvements.

The central objective is to **show how the LuLu Money application could look, work, and feel after the proposed enhancements are introduced**. The work should demonstrate the improvements, not merely describe them.

## 2. Product vision

Evolve LuLu Money into a more intuitive, transparent, personalised, and customer-centric digital financial platform across MENA.

The proposed experience should make common customer activities easier, provide customers with better visibility and control over their financial activity, and maintain a consistent experience across the region while accommodating local market requirements.

## 3. Geographic and product scope

The project covers LuLu Money's customer experience across the Middle East and North Africa. It is **not limited to Oman, the UAE, Egypt, or any single market**.

The product should follow two principles:

### 3.1 Consistent regional experience

Maintain shared design standards, intuitive navigation, consistent customer journeys, and reusable product capabilities across markets.

### 3.2 Market-specific flexibility

Allow the experience and available services to vary according to individual market requirements, including:

- Supported currencies.
- Payment methods.
- Bank and digital-wallet providers.
- Bill-payment providers.
- Available payout methods.
- KYC requirements.
- Regulatory requirements.
- Travel Card availability and conditions.
- Other locally available financial services.

Nationality and residence country may be used to personalise the experience, but must not unnecessarily restrict customers from accessing other supported markets and services. Customers should be able to manage bills from more than one country where supported.

Do not imply that a feature, payment method, provider, or integration available in one country is available throughout MENA.

## 4. Existing application and reference material

Use the LuLu Money application screenshots and screen recording supplied with the project as references for the existing customer experience. Study the supplied material before designing proposed improvements.

The available recording provides observations of:

- Homepage and available services.
- International transfer destination selection.
- Transfer amount and exchange rate.
- Adding a bank beneficiary.
- Recipient confirmation.
- Transfer quotation and delivery estimates.
- Available payment methods.
- Transfer purpose and source-of-funds selection.

Additional observations supplied for this assessment include:

- The homepage emphasis on Top Up compared with bill payments.
- The navigation required to access postpaid bill payments.
- Bank and wallet recipient selection.
- Missing bank and wallet logos.
- Branch locator interactions.
- Limited transfer-purpose options.
- Incomplete Arabic localisation.
- Limited Travel Card product information.
- FAQ and assistant-bot experience.

Treat these as observations and items to investigate, not as proof that every market version of the app behaves identically. Distinguish what is directly observed from what is proposed or still needs verification.

Do not invent existing functionality, integrations, supported providers, technical limitations, or production capabilities.

---

# 5. Proposed product enhancements

The following initiatives form the initial product scope. They should be translated into clear customer journeys and interactive prototype screens.

## 5.1 Homepage and bill-payment experience

### 5.1.1 Give bill payments greater prominence on the homepage

**Current observation:** The homepage provides access to Top Up, while customers need to navigate through additional sections to reach postpaid bill payments. The observed postpaid journey involves navigating through:

`Pay Your Bills → Select Country → Select Category → Choose Provider`

This creates additional navigation for customers who regularly pay recurring bills.

**Proposed improvement:** Redesign the homepage to provide a prominent **Bills & Payments** section with two immediately visible actions:

- **Pay Bills:** Utilities, telecom and media, transportation, and other supported bill categories.
- **Recharge & Top Up:** Mobile recharge, prepaid services, and other supported top-up products.

Both postpaid and prepaid services should be easy to access from the homepage. Do not eliminate Top Up functionality; reorganise the experience so both services receive appropriate visibility. Provide a clear entry point to the customer's saved bills.

### 5.1.2 Personalise bill categories by customer profile and preference

Use nationality, residence country, and customer preferences as signals to make relevant bill-payment services easier to discover.

For example:

- An Indian customer should be able to discover relevant Indian bill-payment services.
- An Egyptian customer should be able to discover relevant Egyptian services.
- A customer residing in the UAE should be able to access supported UAE billers.

Nationality must not be a restriction. Allow customers to:

- Select their preferred bill-payment country.
- Add multiple bill-payment countries.
- Switch between countries.
- Access bill categories and providers based on the selected market.
- Save preferred countries for future access.

### 5.1.3 My Bills – dedicated bill-management centre

Introduce a dedicated homepage feature called **My Bills**. Its purpose is to turn bill payments from isolated transactions into a centralised bill-management experience.

#### Automatic bill retrieval

Whenever a customer opens My Bills, the application should automatically attempt to retrieve outstanding postpaid bill amounts from the customer's saved billers.

Where supported by the biller or payment aggregator, retrieve:

- Outstanding amount.
- Due date.
- Current bill status.
- Minimum amount payable, if applicable.
- Relevant account or reference information.

Show the latest retrieval time and provide a manual refresh option.

If a biller does not support bill enquiries, provide a suitable fallback, such as manual amount entry or a message explaining that the outstanding balance cannot currently be retrieved. Do not display fabricated live balances as actual provider data.

#### Saved bill management

Allow customers to:

- Add billers.
- Save bill accounts.
- Rename saved bills.
- Edit account information.
- Remove billers.
- Create multiple bill groups.
- Organise bills into categories.

Example customer-created groups include **Home**, **Family**, **Personal**, and **Business**.

#### Multiple bill payments

Allow customers to select multiple outstanding bills and pay them through one consolidated checkout experience.

Illustrative example:

| Service | Illustrative amount |
|---|---:|
| Electricity | AED 240 |
| Water | AED 85 |
| Internet | AED 390 |
| **Total** | **AED 715** |

Customers should be able to:

- Select individual bills.
- Select all outstanding bills.
- Deselect bills.
- See the combined amount before payment.
- Choose an eligible payment method.
- Review the payment summary.
- Confirm the payment.

After checkout, retain individual payment statuses and receipts for each bill, even when multiple billers are involved. If one payment fails, clearly identify which payment succeeded and which failed.

#### Postpaid and prepaid support

My Bills should support both service types, while making their differences clear.

**Postpaid:**

- Retrieve outstanding amounts automatically where supported.
- Show due dates.
- Display outstanding balances.
- Allow partial or full payment according to provider rules.

**Prepaid:**

- Allow customers to recharge.
- Choose available denominations or enter an amount.
- Save frequently used prepaid services.
- Repeat previous recharges.

Provide convenient **Pay All** and **Pay Selected** actions. Customers should be able to manage their saved payment lists.

## 5.2 Transaction history and financial insights

### 5.2.1 My Financial Activity

Transform transaction history from a chronological record into a graphical and analytical overview of the customer's activity.

Include monthly summaries and visualisations for:

- Monthly total transaction activity.
- Monthly bill payments.
- Monthly mobile recharges.
- Monthly remittance activity.
- Month-on-month comparisons.
- Transaction frequency.

Use clear bar charts and other appropriate visualisations.

### 5.2.2 Spending and activity categories

Separate different types of customer activity, such as:

- Bill payments.
- Mobile and prepaid recharges.
- International remittances.
- Other payments.

Do not incorrectly classify international remittances as ordinary personal-consumption expenditure. Show remittance activity separately from bill payments and other spending.

### 5.2.3 Transaction insights and controls

Allow customers to:

- Filter by date.
- Filter by transaction type.
- Filter by destination country.
- Filter by beneficiary.
- Review monthly and annual activity.
- Access individual transaction details.
- Download or view statements where supported.

The customer should be able to understand their financial activity at a glance without inspecting every individual transaction. Use realistic illustrative data and make charts interactive where practical.

## 5.3 LuLu Travel Card product discovery and transparency

Create a dedicated Travel Card information section because the existing entry does not adequately explain the product, its benefits, charges, or where customers can use it.

The page should explain:

**Product information**

- What the LuLu Travel Card is.
- Who is eligible.
- What it is designed for.
- How it works.

**Benefits and capabilities**

- Main customer benefits.
- Supported currencies.
- International usage capabilities.
- Online and physical payment capabilities, where supported.
- Security and card-management features.

**Fees and charges**

- Card issuance fees.
- Annual or maintenance fees.
- Loading fees.
- Currency conversion charges.
- ATM withdrawal charges.
- Foreign transaction charges.
- Other applicable charges.

**Usage**

- Where the card can be used.
- Supported currencies.
- How customers load funds.
- How customers check balances.
- How customers manage the card.

Introduce a transparent fee breakdown and a clear call to action to apply for, activate, or manage the card, depending on actual product availability.

**Accuracy requirement:** Do not invent actual Travel Card benefits, fees, limits, or supported currencies. Use verified LuLu product information when available. Where information is unavailable, use clearly marked placeholders such as **To be confirmed**.

## 5.4 Payment methods and credit-card funding

### 5.4.1 Credit-card funding

The proposed enhancement is to let customers use their existing credit cards to fund eligible payments. This does **not** mean introducing a new LuLu-branded credit card.

Potential applications include:

- International remittances.
- Eligible bill payments.
- Eligible prepaid recharges.

### 5.4.2 Improved payment-method selection

Redesign payment selection to clearly distinguish:

- Debit cards.
- Credit cards.
- Google Pay.
- Apple Pay, where supported.
- Bank transfers.
- Other available local payment methods.

### 5.4.3 Payment experience enhancements

Provide:

- Clear debit- and credit-card identification.
- Secure card saving for future payments.
- Applicable fee disclosure.
- Complete transaction amount before confirmation.
- Clear explanations of applicable restrictions.
- Secure authentication, including 3D Secure where required.
- Clear payment confirmation.
- Understandable decline and failure messages.
- Ability to retry using another eligible payment method.

Payment availability must be configurable by market, card issuer, payment provider, and transaction type. Do not imply that credit-card funding is universally supported across all countries.

Demonstrate the complete card-payment experience using simulated transactions. Do not connect to real financial systems or process actual payments.

## 5.5 International transfer experience

### 5.5.1 Redesign bank and digital-wallet recipient selection

**Current observation:** Within `Add Recipient → Add Someone Else → Select Bank`, bank institutions and digital-wallet providers are mixed together. The interface does not consistently display institution logos, and the distinction between bank accounts and digital wallets is unclear. There is also an inconsistency between wallet options displayed on the homepage and those available in recipient selection.

**Proposed improvement:** Separate beneficiary selection into two clear categories.

**Bank Account**

- Supported banks.
- Official bank logos.
- Bank names.
- Search functionality.
- Relevant account requirements.

**Digital Wallet**

- Supported wallet providers.
- Official wallet logos.
- Wallet names.
- Search functionality.
- Relevant wallet account requirements.

Additional improvements:

- Add search and filtering.
- Display only supported providers for the selected destination and payout route.
- Improve recipient information forms.
- Show the required information for each provider.
- Avoid requesting unnecessary duplicate information.
- Add clear field validation.
- Allow customers to save and manage beneficiaries.
- Make it easy to repeat previous transfers.

Use authentic provider logos only when they can be verified. Otherwise, use clearly identified illustrative placeholders.

### 5.5.2 Improve purpose-of-transfer selection

**Current observation:** The observed transfer journey provides only two purpose options: **Family Maintenance** and **Savings**.

**Proposed improvement:** Design a more comprehensive and customer-friendly purpose-selection experience. Investigate and demonstrate illustrative categories such as:

- Family support.
- Education.
- Medical expenses.
- Accommodation.
- Personal savings.
- Personal expenses.
- Other.

Allow market-specific configuration of available options according to corridor requirements and applicable compliance obligations. Do not assume that all purpose categories are legally or operationally permitted across all markets. Keep explanations clear and easy to understand.

The aim is to make purpose selection more representative of real customer needs while maintaining regulatory requirements.

## 5.6 Customer support and physical locations

### 5.6.1 Improve FAQ and Assistant Bot

Enhance the customer-support experience in three main areas.

**Improved FAQ**

- Searchable FAQs.
- Logical categories.
- Clear answers.
- Frequently asked questions surfaced prominently.
- Full Arabic and English localisation.
- Access from relevant application screens.

**Contextual assistant**

The assistant should understand the customer's current journey and help with tasks such as:

- Adding a beneficiary.
- Understanding payment methods.
- Explaining fees and delivery expectations.
- Guidance on failed transactions.
- Explaining transaction status.
- Bill-payment enquiries.

**Transaction-related assistance**

Where appropriate, and after secure customer verification, allow customers to enquire about a specific transaction. Show relevant information and guidance without exposing sensitive account information.

**Human escalation**

Allow customers to escalate to a human support agent when the automated assistant cannot resolve the issue. Clearly show available support channels and the escalation process.

For the prototype, simulate the assistant using predefined realistic responses. Do not claim it is connected to LuLu's actual customer-service systems or an actual AI backend.

### 5.6.2 Fix and redesign Branch Locator

**Current observation:** The observed Branch Locator / Branches Near You functionality does not navigate to a meaningful destination.

**Proposed improvement:** Demonstrate a proper branch locator with:

- Interactive map-style view.
- Nearby branches.
- List view of branches.
- Search by location.
- Distance from the customer.
- Branch address.
- Opening hours.
- Contact details.
- Directions and navigation option.

Allow manual location search if the customer does not provide location access. Use verified branch information where available. If actual branch data is unavailable, use clearly marked illustrative branch entries and simulated map locations. Do not display fictional branches as real LuLu locations.

## 5.7 Arabic localisation and regional experience

### 5.7.1 Complete Arabic localisation

**Current observation:** Switching the application language to Arabic does not translate all sections. For example, certain labels within Services and More remain in English.

**Proposed improvement:** Provide complete Arabic localisation across:

- Homepage.
- Main navigation.
- Services.
- More menu.
- Payment categories.
- Bill-payment experience.
- Beneficiary selection.
- Transfer journey.
- Payment methods.
- Transaction history.
- FAQs.
- Assistant bot.
- Error messages.
- Notifications.
- Confirmation screens.

### 5.7.2 Right-to-left support

When the customer switches to Arabic:

- Correctly implement RTL layouts.
- Adjust navigation and alignment.
- Use suitable Arabic typography.
- Ensure proper text hierarchy.
- Check icon and navigation placement.
- Correctly display mixed Arabic and English text.
- Preserve correct display of IBANs, card numbers, account identifiers, and transaction references.

The entire interface should switch consistently. Provide a visible English/Arabic language switch in the prototype and demonstrate both experiences.

Do not leave untranslated English navigation labels in the Arabic interface unless they are proper names or technical identifiers that genuinely require them.

# 6. Design and experience principles

The prototype must look and behave like a credible, modern financial-services application.

Use the existing LuLu Money application as the reference for brand identity and visual consistency. Preserve recognisable brand elements while improving the design where necessary.

Prioritise:

- Clean layouts.
- Clear visual hierarchy.
- Intuitive navigation.
- Consistent spacing.
- Professional typography.
- Appropriate iconography.
- Accessible contrast.
- Modern mobile-application components.
- Clear calls to action.
- Useful loading, success, error, and empty states.

Avoid:

- Generic AI dashboard designs.
- Excessive decoration.
- Unnecessary animations.
- Overly complicated interfaces.
- Inconsistent components.
- Excessive text in mobile screens.
- Unsubstantiated functionality.
- Screens that cannot be interacted with.

The result should feel like a realistic next-generation version of LuLu Money, not an unrelated banking application.

# 7. Prototype architecture and customer journeys

Organise the prototype into a coherent customer application. Suggested navigation:

- Home.
- Send Money.
- Pay Bills.
- My Bills.
- Activity.
- Services.
- More.

The exact navigation structure may be refined if another structure provides a more intuitive customer experience. Provide working navigation and back actions.

Build complete demonstrations for the major proposed experiences, particularly:

1. Redesigned homepage.
2. Bill payments and My Bills.
3. Automatic postpaid bill-retrieval simulation.
4. Multiple bill payment.
5. Credit-card funding.
6. Financial Activity dashboard.
7. Travel Card information.
8. Bank and wallet recipient selection.
9. Purpose-of-transfer selection.
10. Arabic-language experience.
11. FAQ and Assistant Bot.
12. Branch Locator.

Do not create disconnected mockups. Connect the screens into realistic journeys.

### Example: bill-payment journey

`Home → My Bills → Retrieve saved bill amounts → Select multiple bills → Choose credit card → Review fees → Confirm simulated payment → View individual receipts`

### Example: international transfer journey

`Home → Send Money → Select Destination → Add Recipient → Choose Bank Account or Wallet → Enter Details → Select Purpose → Choose Payment Method → Review Transfer → View Simulated Confirmation`

# 8. Before-and-after presentation

For each enhancement, include a concise explanation of:

**Current experience:** What the application currently shows, based on supplied evidence.

**Customer friction:** Where the customer faces difficulty or unnecessary steps.

**Proposed improvement:** What changes in the redesigned experience.

**Expected customer benefit:** Why the change improves the customer experience.

Where possible, provide an interactive before-and-after comparison.

Clearly distinguish:

- Directly observed existing functionality.
- Proposed design.
- Simulated data.
- Unverified assumptions.

Do not claim that improvements have already been implemented or that their business impact has been measured.

# 9. Technical deliverables

The primary output must be a **complete, self-contained HTML file**.

Requirements:

- HTML, CSS, and JavaScript in one file.
- No required installation.
- Opens directly in a modern web browser.
- Responsive for smartphones, tablets, and desktops.
- Functional navigation.
- Interactive forms.
- Working demonstrations of proposed customer journeys.
- Functional charts where relevant.
- English and Arabic language switching.
- RTL support.
- Simulated payment transactions.
- Simulated bill enquiries.
- Appropriate success, failure, and loading states.

Avoid relying on external libraries, remote APIs, or internet connectivity for essential functionality. If external visual assets are used, include appropriate fallbacks.

Use simulated backend data and clearly identify it as prototype data.

No real payments, banking transactions, customer information, or financial integrations should be performed.

# 10. Quality assurance

Before delivering the final file:

- Test all navigation.
- Test every interactive button.
- Test the entire bill-payment journey.
- Test multiple bill selection.
- Test automatic bill-retrieval simulation.
- Test payment-method selection.
- Test simulated credit-card payment.
- Test transaction analytics.
- Test beneficiary selection.
- Test language switching.
- Test Arabic RTL layout.
- Test FAQ and assistant interactions.
- Test branch-locator interactions.
- Test the application on mobile and desktop screen sizes.
- Check for broken or misleading interactions.

Do not leave placeholder buttons that do nothing. If a feature cannot be fully implemented, provide a meaningful simulated demonstration and clearly label its limitations.

# 11. Additional improvements reserved for future input

Additional ideas may be added as the project develops. Do not independently expand the scope with unrelated major features.

- **Future improvement 1:** [INSERT FUTURE IMPROVEMENT]
- **Future improvement 2:** [INSERT FUTURE IMPROVEMENT]
- **Future improvement 3:** [INSERT FUTURE IMPROVEMENT]

# 12. Final expected deliverables

Create and deliver:

1. The complete, self-contained HTML prototype.
2. A brief explanation of what has been built.
3. A list of the improvements demonstrated.
4. Instructions for navigating and interacting with the prototype.
5. A list of simulated features and data.
6. Assumptions and product information that still require verification.

The prototype must be suitable for a live demonstration to senior management.

## Final direction

Think like a product leader responsible for improving a major regional fintech application.

Do not simply make the screens look attractive. Every proposed change must solve a recognisable customer problem, improve usability, provide meaningful value, or remove unnecessary friction.

Prioritise functionality, clarity, consistency, and customer experience.

**The ambition is to demonstrate how LuLu Money can evolve into a more intuitive, transparent, personalised, and customer-centric digital financial platform across the Middle East and North Africa.**

Build the actual interactive prototype. Do not stop at a written proposal, design description, wireframe, or code snippet. Deliver the finished, tested HTML file.
