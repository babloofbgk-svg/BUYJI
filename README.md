# BUYJI Marketplace v2 — Frontend Demo

This is a responsive single-file frontend prototype for the BUYJI marketplace.

## Included in this prototype
- One marketplace with seller name shown on each product
- Categories including साग
- Customer, Seller, Admin and Delivery interface previews
- Seller product submission with Admin approval workflow (demo)
- Admin product stock / out-of-stock controls
- Order list, status updates and customer cancellation (demo)
- Delivery person list, area assignment and order assignment (demo)
- Help Desk demo UI

## Important production limitation
This is NOT a production e-commerce backend. Demo data is stored in the current browser's localStorage and is not shared across devices. The role selector is only a UI preview, not secure authentication. Do not use it to process real customer data or orders.

Before launch, connect a secure backend and database, implement server-side role permissions, mobile OTP and email verification, password/session security, order/payment handling, notifications, audit logs, and backups. Never store admin passwords or OTP secrets in frontend JavaScript.

## Install
Replace the existing repository `index.html` with the supplied `index.html` after backing up the current version. GitHub Pages will publish the static demo once committed. Production authentication and shared order management require backend integration.
