=== ifthenpay | Payments for LifterLMS ===
Contributors: ifthenpay
Tags: LifterLMS, payments, multibanco, mb way, payshop
Requires at least: 6.4
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 1.0.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Adds ifthenpay payment methods to LifterLMS: cards, wallets, and local payment options; supports secure one-time payments via pay-by-link.

== Description ==

This plugin integrates the ifthenpay payment gateway with LifterLMS to enable seamless payment collection directly from the LifterLMS checkout. Payments are processed through a secure pay-by-link system, ensuring that no sensitive card or banking data is stored on your website. Students can complete payments using their preferred method via a secure payment page. After placing their order, students are redirected to ifthenpay's secure hosted payment page to complete the transaction; ifthenpay then sends a server-side callback, and LifterLMS completes the order, enrolls the student and sends the receipt automatically.

In plain terms you get:

* One-time payments for your courses and memberships, right from the native LifterLMS checkout
* Payment amount automatically follows the LifterLMS order total (access plan price, sales and coupons)
* Merchant backoffice (basic sales) on web + mobile
* Secure automatic payment confirmations (no card numbers stored)

All settings are made in LifterLMS and in your ifthenpay Backoffice. The plugin is built so site owners can manage payments without needing deep technical knowledge.

== Key Features ==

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

== Requirements ==

* An active ifthenpay merchant account — [subscribe here](https://ifthenpay.com/aderir/) to obtain your credentials.
* A LifterLMS Gateway Key (request this from ifthenpay support/helpdesk).
* The payment methods you want enabled on that Gateway Key (our helpdesk team will guide you).
* WordPress 6.4+ and PHP 7.4+, and LifterLMS installed and activated.
* LifterLMS currency set to Euro (€).
* HTTPS (SSL) enabled on your site.

== Installation ==

1. **Install:** Upload the plugin zip via `Plugins → Add New → Upload`, or install from WordPress.org and Activate.
2. **Credentials:** Ensure your ifthenpay account has an active LifterLMS Gateway Key with the desired payment methods enabled.
3. **Step 1 — Open the settings (screenshot 1):** Open **LifterLMS** in the admin menu (1), click **Settings** (2), open the **Checkout** tab (3) and click **ifthenpay** (4).
4. **Step 2 — Connect (screenshot 2):** Next to **Account**, click **Connect**, paste your **Backoffice Key** (1) and click **Connect** (2).
5. **Step 3 — Enable ifthenpay (screenshot 3):** Tick **Enable ifthenpay** (1), set the **Title** (2), **Checkout logo** (3) and **Description** (4) students see at checkout, then click **Save Changes** (5).
6. **Step 4 — Gateway Key and methods (screenshot 4):** Choose your **Gateway Key** if you have more than one (1). Tick the **payment methods** to offer, star the **default method**, and click **Request activation** for any method that isn't active yet (2). Set the **Payment page description** (3) and the **Expiry days** for unpaid payment links (4). These settings save automatically and apply to every course and membership.
7. **Students:** At checkout they fill in their billing details (1), choose ifthenpay (2) and click Buy Now (3) (screenshot 5). On the ifthenpay payment page they check the amount and order ID (1), choose how to pay (2) and follow that method's instructions (3) (screenshot 6). Once ifthenpay confirms the payment, the order in My Account shows Completed (1), the student can open the course (2), and the transaction shows the amount and method (3) (screenshot 7).
8. **Done:** There's nothing to set per course: ifthenpay shows at checkout for every one-time access plan, as long as your LifterLMS currency is Euro. Paid orders complete on their own, and the ifthenpay payment shows on the LifterLMS order (screenshot 8).

== Frequently Asked Questions ==

= Does this plugin require LifterLMS? =

Yes. LifterLMS must be installed and active to use this plugin.

= Does it support recurring payments? =

No. This version supports only one-time payments via pay-by-link. ifthenpay is hidden at checkout for access plans with recurring payments.

= Which currency does it support? =

Euro only. If your LifterLMS currency is set to anything else, ifthenpay is hidden at checkout and the admin shows a notice.

= Are payment details stored? =

No. The plugin does not store card numbers or full bank details. Only minimal references required for payment matching are kept, on the LifterLMS order.

= Which payment methods are supported? =

Any ifthenpay method attached to your Gateway Key (e.g. Multibanco, MB WAY, Payshop, Pix, Credit Card, and more).

= How does the payment process work? =

After placing the order at checkout, students are redirected to a secure ifthenpay-hosted payment page. Once payment is completed, the status is updated automatically via callback: LifterLMS completes the order, enrolls the student and sends the receipt, and the student is taken back to the LifterLMS order confirmation.

= What happens if a payment fails? =

The order stays Pending Payment, and the attempt is marked as Failed (or Cancelled) on the LifterLMS order. The student can try again from the order page in My Account.

= How do refunds work? =

Refunds are handled manually: refund the student through your ifthenpay Backoffice, then record it with LifterLMS's own Refund button on the order.

= Is there a sandbox? =

ifthenpay may provide test entities; if unavailable, use a low-value live test.

= How secure is the integration? =

Requests are encrypted over HTTPS; no sensitive payment data is stored.

= Does ifthenpay's addon for LifterLMS accept webhooks (callbacks)? =

Yes! ifthenpay's addon for LifterLMS accepts webhooks (callbacks).

== External Services ==

This plugin integrates with the ifthenpay payment platform to process payments for LifterLMS orders. ifthenpay is a third-party service that provides secure payment processing for local payment methods such as Multibanco, MB WAY, Payshop, and Pix, plus Credit Card and more, depending on what's enabled on your account.

**LifterLMS**

* What it is and what it is used for: A learning management system plugin used to sell courses and memberships. This plugin extends its payment capabilities.

**ifthenpay Backoffice & Integrations**

* What it is and what it is used for: The ifthenpay Backoffice is the merchant dashboard used to manage integrations and payment configurations. The plugin uses the ifthenpay API to generate payment links and validate transactions.
* What data is sent and when:
    * During setup: Backoffice Key and Gateway Key for authentication and configuration retrieval.
    * During payment processing: Order reference ID, amount, description, enabled payment method accounts, success/error/cancel return URLs, language, link expiry date, and optionally the selected payment method position. No student name, email, or address data is included in this request.
    * During webhook registration: the Gateway Key, its anti-phishing key and this site's callback URL, so ifthenpay can notify the site directly when a payment resolves.
    * During payment method activation requests: when an admin requests activation of a new payment method from LifterLMS → Settings → Checkout → ifthenpay, an email is sent to ifthenpay support (suporte@ifthenpay.com) containing the Backoffice Key, Gateway Key, the requested payment method, the admin's email address, site URL, site name, WordPress version, LifterLMS version, and plugin version.
    * During callbacks: Payment status and payment method.
* End-User License Agreement (EULA): [https://ifthenpay.com/eula/](https://ifthenpay.com/eula/)
* Privacy Policy: [https://ifthenpay.com/politica-de-privacidade/](https://ifthenpay.com/politica-de-privacidade/)

All network requests are performed server-side over HTTPS. Sensitive credentials are stored securely and are not publicly exposed. No raw card or bank details are stored.

== Screenshots ==

1. (Admin Only) Step 1: open LifterLMS → Settings → Checkout → ifthenpay
2. (Admin Only) Step 2: connect your ifthenpay account with the Backoffice Key
3. (Admin Only) Step 3: enable ifthenpay and set what students see at checkout
4. (Admin Only) Step 4: choose the Gateway Key, payment methods, description and expiry
5. (Customers Experience) LifterLMS Checkout
6. (Customers Experience) ifthenpay Payment Gateway Secure Payment Page
7. (Customers Experience) Paid order in My Account
8. (Admin Only) The ifthenpay payment on the LifterLMS order

== Changelog ==

Releases that fix a security issue say so in their entry, prefixed with **Security:**.

= 1.0.0 =
* Initial public release: ifthenpay Pay by Link gateway for the LifterLMS checkout, webhook-confirmed payments that complete the LifterLMS order and enroll the student, ifthenpay payment details on the LifterLMS order screen, "Pay now" for pending orders in My Account, one open payment link per student and course, and automatic expiry labeling of stale payment links.

== Upgrade Notice ==

= 1.0.0 =
Initial public release.

== Support ==

For assistance use the WordPress.org support forum: https://wordpress.org/support/plugin/ifthenpay-payments-for-lifterlms/

Pre-checks:

* Payment method enabled on Gateway Key AND mapped to Integration
* LifterLMS currency set to Euro (€)
* Running current recommended versions of WordPress, PHP, & LifterLMS

Commercial helpdesk available (no direct email required): https://helpdesk.ifthenpay.com/

* ifthenpay support: suporte@ifthenpay.com
* LifterLMS docs: https://lifterlms.com/docs/

== Security ==

Found a security issue? Please report it privately to suporte@ifthenpay.com with "Security" in the subject, rather than in the public support forum. Include the plugin version, the steps to reproduce, and what an attacker could do. We'll confirm we got your report and keep you posted until a fix ships. See SECURITY.md in the plugin folder for the full policy.
