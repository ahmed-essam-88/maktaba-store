# MAKTABA

A small Arabic/English bookshop built with Next.js (App Router). Catalogue with search and sections, book pages, cart, a manual-transfer checkout, order confirmation, and an admin area for books and orders.

- Full name in the footer and on the About page: احمد عصام محمد توفيق حسن
- Contact and payment: 01203151804 (Vodafone Cash / InstaPay). Payment is a transfer; orders are confirmed by hand.
- No payment gateway, no card data, no database. Books and orders live in `data/*.json`; in production they are read and written through the GitHub Contents API when `GH_TOKEN_STORE` is set.
- Admin sign-in: owner email (`ADMIN_EMAIL`, default hmada12hoka@gmail.com) plus `ADMIN_PASSWORD`. Without `ADMIN_PASSWORD` the admin is closed.
- Arabic UI uses El Messiri; the layout is RTL on `/ar`.


## Privacy

The site never stores a visitor's name, phone, address, note or transfer reference. Orders and enrolments keep only a reference, item or course, quantity, amount, status and timestamp. Visitors type their details into the form, but those stay in the browser: the page builds a WhatsApp message to the owner from them and nothing is sent to the server.
