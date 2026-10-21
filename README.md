<a name="top"></a>

# ifthenpay | Payments for LifterLMS

Adds ifthenpay payment methods to LifterLMS: cards, wallets, and local payment options; supports secure one-time payments via pay-by-link.

---

## Table of Contents

- [Description](#description)
- [Key Features](#key-features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Frequently Asked Questions](#frequently-asked-questions)
- [External Services](#external-services)
- [Screenshots](#screenshots)
- [Support](#support)
- [Security](#security)
- [Changelog](#changelog)

### Description

This plugin integrates the ifthenpay payment gateway with LifterLMS to enable seamless payment collection directly from the LifterLMS checkout. Payments are processed through a secure pay-by-link system, ensuring that no sensitive card or banking data is stored on your website. Students can complete payments using their preferred method via a secure payment page. After placing their order, students are redirected to ifthenpay's secure hosted payment page to complete the transaction; ifthenpay then sends a server-side callback, and LifterLMS completes the order, enrolls the student and sends the receipt automatically.

**In plain terms you get:**

- One-time payments for your courses and memberships, right from the native LifterLMS checkout
- Payment amount automatically follows the LifterLMS order total (access plan price, sales and coupons)
- Merchant backoffice (basic sales) on web + mobile
- Secure automatic payment confirmations (no card numbers stored)

All settings are made in LifterLMS and in your ifthenpay Backoffice. The plugin is built so site owners can manage payments without needing deep technical knowledge.

### Key Features

1. Full integration with LifterLMS as a native payment gateway, next to Manual, Stripe and PayPal
2. Secure transactions
3. Automatic payment confirmation: the order completes and the student is enrolled as soon as ifthenpay confirms the payment
4. Support for multiple payment methods (Multibanco, MB WAY, Payshop, Pix, Credit Card and more — whatever's enabled on your Gateway Key)
5. Payment methods catalog synced live from your ifthenpay account, with in-admin "Request Activation" for methods not yet enabled
6. Secure full-page redirect to ifthenpay's hosted payment page
7. Real-time payment status on the LifterLMS order screen (reference, status, method, request ID and payment link)
8. "Pay now" button in the student's My Account for orders still waiting for payment
9. One open payment link per student and course, so the same course can't be paid twice
10. Multi-language support (EN, ES, FR, PT)
11. Security first (no card data stored)

### Requirements

- An active ifthenpay merchant account — [subscribe here](https://ifthenpay.com/aderir/) to obtain your credentials.
- A LifterLMS Gateway Key (request this from ifthenpay support/helpdesk).
- The payment methods you want enabled on that Gateway Key (our helpdesk team will guide you).
- WordPress 6.4+ and PHP 7.4+, and LifterLMS installed and activated.
- LifterLMS currency set to Euro (€).
- HTTPS (SSL) enabled on your site.

### Installation

1. **Install:** Upload the plugin zip via `Plugins → Add New → Upload`, or install from WordPress.org and Activate.
2. **Credentials:** Ensure your ifthenpay account has an active LifterLMS Gateway Key with the desired payment methods enabled.
3. **Setup:** Follow the four steps below. The numbers in each list match the red markers on its screenshot.

#### Step 1 — Open the ifthenpay settings

![Step 1: open LifterLMS → Settings → Checkout → ifthenpay](.wordpress-org/screenshot-1.png)

1. Open **LifterLMS** in the admin menu.
2. Click **Settings**.
3. Open the **Checkout** tab.
4. Click **ifthenpay**.

#### Step 2 — Connect your ifthenpay account

![Step 2: connect your ifthenpay account with the Backoffice Key](.wordpress-org/screenshot-2.png)

1. Next to **Account**, click **Connect**, then paste your **Backoffice Key**.
2. Click **Connect**.

#### Step 3 — Enable ifthenpay at checkout

![Step 3: enable ifthenpay and set what students see at checkout](.wordpress-org/screenshot-3.png)

1. Tick **Enable ifthenpay**.
2. **Title**: the name students see at checkout.
3. **Checkout logo**: show the ifthenpay logo next to the payment method logos, or only the method logos.
4. **Description**: the text students see at checkout.
5. Click **Save Changes**.

#### Step 4 — Choose your Gateway Key and payment methods

![Step 4: choose the Gateway Key, payment methods, description and expiry](.wordpress-org/screenshot-4.png)

1. Choose your **Gateway Key** (only needed if you have more than one).
2. Tick the **payment methods** to offer and star the **default method**. For a method that isn't active yet, click **Request activation**.
3. **Payment page description**: shown on the ifthenpay payment page (empty uses your site name).
4. **Expiry days**: how long an unpaid payment link stays valid.

These ifthenpay account settings save automatically and apply to every course and membership.

#### What your students see

![LifterLMS Checkout](.wordpress-org/screenshot-5.png)

1. Fill in your **billing details**.
2. Choose **ifthenpay**. The logos show the payment methods you can use.
3. Click **Buy Now** to go to the ifthenpay payment page.

![ifthenpay Payment Gateway Secure Payment Page](.wordpress-org/screenshot-6.png)

1. Check the **amount** and the order **ID** (your LifterLMS order reference).
2. Choose **how to pay**. The default method you starred in the settings is preselected.
3. Follow the method’s instructions, e.g. **Continue to payment** for a card.

![Paid order in My Account](.wordpress-org/screenshot-7.png)

1. Once ifthenpay confirms the payment, the order is **Completed** on its own.
2. The student is enrolled and can open the **course** right away.
3. The **transaction** shows the amount and the payment method used.

#### That's it

There's nothing to set per course: ifthenpay shows at checkout for every one-time access plan, as long as your LifterLMS currency is Euro. When a student pays, the order completes on its own:

![The ifthenpay payment on the LifterLMS order](.wordpress-org/screenshot-8.png)

1. The **ifthenpay** block: reference, status, payment method, request ID and, while unpaid, the payment link.
2. LifterLMS completes the order on its own once ifthenpay confirms the payment.
3. **Order Notes** log every step: link created, payment confirmed.

### Frequently Asked Questions

<details>
<summary><strong>Does this plugin require LifterLMS?</strong></summary>
Yes. LifterLMS must be installed and active to use this plugin.
</details>

<details>
<summary><strong>Does it support recurring payments?</strong></summary>
No. This version supports only one-time payments via pay-by-link. ifthenpay is hidden at checkout for access plans with recurring payments.
</details>

<details>
<summary><strong>Which currency does it support?</strong></summary>
Euro only. If your LifterLMS currency is set to anything else, ifthenpay is hidden at checkout and the admin shows a notice.
</details>

<details>
<summary><strong>Are payment details stored?</strong></summary>
No. The plugin does not store card numbers or full bank details. Only minimal references required for payment matching are kept, on the LifterLMS order.
</details>

<details>
<summary><strong>Which payment methods are supported?</strong></summary>
Any ifthenpay method attached to your Gateway Key (e.g. Multibanco, MB WAY, Payshop, Pix, Credit Card, and more).
</details>

<details>
<summary><strong>How does the payment process work?</strong></summary>
After placing the order at checkout, students are redirected to a secure ifthenpay-hosted payment page. Once payment is completed, the status is updated automatically via callback: LifterLMS completes the order, enrolls the student and sends the receipt, and the student is taken back to the LifterLMS order confirmation.
</details>

<details>
<summary><strong>What happens if a payment fails?</strong></summary>
The order stays Pending Payment, and the attempt is marked as Failed (or Cancelled) on the LifterLMS order. The student can try again from the order page in My Account.
</details>

<details>
<summary><strong>How do refunds work?</strong></summary>
Refunds are handled manually: refund the student through your ifthenpay Backoffice, then record it with LifterLMS's own Refund button on the order.
</details>

<details>
<summary><strong>Is there a sandbox?</strong></summary>
ifthenpay may provide test entities; if unavailable, use a low-value live test.
</details>

<details>
<summary><strong>How secure is the integration?</strong></summary>
Requests are encrypted over HTTPS; no sensitive payment data is stored.
</details>

<details>
<summary><strong>Does ifthenpay's addon for LifterLMS accept webhooks(Callbacks)?</strong></summary>
Yes! ifthenpay's addon for LifterLMS accepts webhooks(callbacks).
</details>

### External Services

This plugin integrates with the ifthenpay payment platform to process payments for LifterLMS orders. ifthenpay is a third-party service that provides secure payment processing for local payment methods such as Multibanco, MB WAY, Payshop, and Pix, plus Credit Card and more, depending on what's enabled on your account.

- **LifterLMS**
  - **What it is and what it is used for**: A learning management system plugin used to sell courses and memberships. This plugin extends its payment capabilities.

- **ifthenpay Backoffice & Integrations**
  - **What it is and what it is used for**: The ifthenpay Backoffice is the merchant dashboard used to manage integrations and payment configurations. The plugin uses the ifthenpay API to generate payment links and validate transactions.
  - **What data is sent and when**:
    - During setup: Backoffice Key and Gateway Key for authentication and configuration retrieval.
    - During payment processing: Order reference ID, amount, description, enabled payment method accounts, success/error/cancel return URLs, language, link expiry date, and optionally the selected payment method position. No student name, email, or address data is included in this request.
    - During webhook registration: the Gateway Key, its anti-phishing key and this site's callback URL, so ifthenpay can notify the site directly when a payment resolves.
    - During payment method activation requests: when an admin requests activation of a new payment method from `LifterLMS → Settings → Checkout → ifthenpay`, an email is sent to ifthenpay support (suporte@ifthenpay.com) containing the Backoffice Key, Gateway Key, the requested payment method, the admin's email address, site URL, site name, WordPress version, LifterLMS version, and plugin version.
    - During callbacks: Payment status and payment method.
  - **End-User License Agreement (EULA)**: [EULA](https://ifthenpay.com/eula/)
  - **Privacy Policy**: [Privacy Policy](https://ifthenpay.com/politica-de-privacidade/)

All network requests are performed server-side over HTTPS. Sensitive credentials are stored securely and are not publicly exposed. No raw card or bank details are stored.

### Screenshots

Below are screenshots demonstrating key features and interfaces of the plugin:

1. **(Admin Only) Step 1: open LifterLMS → Settings → Checkout → ifthenpay**
   ![Open the ifthenpay settings](.wordpress-org/screenshot-1.png)
2. **(Admin Only) Step 2: connect your ifthenpay account with the Backoffice Key**
   ![Backoffice Connect](.wordpress-org/screenshot-2.png)
3. **(Admin Only) Step 3: enable ifthenpay and set what students see at checkout**
   ![Gateway Settings](.wordpress-org/screenshot-3.png)
4. **(Admin Only) Step 4: choose the Gateway Key, payment methods, description and expiry**
   ![Payment Methods](.wordpress-org/screenshot-4.png)
5. **(Customers Experience) LifterLMS Checkout**
   ![Checkout](.wordpress-org/screenshot-5.png)
6. **(Customers Experience) ifthenpay Payment Gateway Secure Payment Page**
   ![Secure Payment Page](.wordpress-org/screenshot-6.png)
7. **(Customers Experience) Paid order in My Account**
   ![Paid order](.wordpress-org/screenshot-7.png)
8. **(Admin Only) The ifthenpay payment on the LifterLMS order**
   ![Order Details](.wordpress-org/screenshot-8.png)

### Support

For assistance use the [WordPress.org support forum](https://wordpress.org/support/plugin/ifthenpay-payments-for-lifterlms/):

Pre-checks:

- Payment method enabled on Gateway Key AND mapped to Integration
- LifterLMS currency set to Euro (€)
- Running current recommended versions of WordPress, PHP, & LifterLMS

Commercial helpdesk available (no direct email required): [helpdesk.ifthenpay.com](https://helpdesk.ifthenpay.com/)

- **ifthenpay support**: [suporte@ifthenpay.com](mailto:suporte@ifthenpay.com)
- **LifterLMS docs**: [LifterLMS docs](https://lifterlms.com/docs/)

### Security

Found a security issue? Please report it privately to [suporte@ifthenpay.com](mailto:suporte@ifthenpay.com) with "Security" in the subject, rather than in the public support forum. See [SECURITY.md](SECURITY.md) for the full policy.

### Changelog

Releases that fix a security issue say so in their entry, prefixed with **Security:**.

#### 1.0.0

- Initial public release: ifthenpay Pay by Link gateway for the LifterLMS checkout, webhook-confirmed payments that complete the LifterLMS order and enroll the student, ifthenpay payment details on the LifterLMS order screen, "Pay now" for pending orders in My Account, one open payment link per student and course, and automatic expiry labeling of stale payment links.
