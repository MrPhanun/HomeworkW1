# L'Or de Cambodge

L'Or de Cambodge is a web system we made for a men's formalwear shop in Cambodia. It handles the online shop, selling in the store, suit rentals, tailoring, and reports for the owner.

## Demo Link

Live site: https://lordecambodge.great-site.net

When you open it you'll see the login page first. Customers can sign up for their own account. Staff log in with their account, or with a PIN.

## Table of Contents

- [Business Understanding](#business-understanding)
- [Data Understanding](#data-understanding)
- [Screenshots](#screenshots)
- [Technologies](#technologies)
- [Setup](#setup)
- [Approach](#approach)
- [Status](#status)
- [Credits](#credits)

## Business Understanding

The shop sells and rents suits, blazers, trousers, shirts, shoes, ties and accessories. It also does alterations and custom tailoring.

A lot of small shops like this still keep records on paper or in different Excel files. Because of that it's hard to know things like how many suits are left in size 50, which rented suits haven't come back yet, or which tailoring jobs are still waiting. The owner also can't easily see what sells best or which staff are doing well.

So our goal was to put everything in one system, so each person in the shop can do their daily work and the owner can see the numbers.

There are 5 types of users:

- **Client** – looks at products, places orders, books appointments, and gets loyalty points
- **Seller** – uses the POS to sell, handles orders, refunds, rentals and customers
- **Tailor** – works on alteration tickets and appointments
- **Manager** – does what a seller does, plus stock, products, promotions and reports
- **Admin** – can do everything, including managing staff and shop settings

Some questions we wanted the system to answer for the owner:

- Which products sell the most?
- What is running low in stock?
- How much has each staff member sold?
- Are promotions worth it?
- Which rentals are late?

## Data Understanding

These are the main kinds of data the system keeps:

- **Products** – name, category, fabric, fit, colour, price, cost, and stock for each size (suits come in sizes 46–56, trousers 30–38, shirts S–XL)
- **Categories** – Suits, Blazers, Trousers, Shirts, Shoes, Ties, Accessories
- **Users** – name, email, phone, role, how much discount they can give, commission, and loyalty points
- **Orders** – what was bought or rented, price, discount and status
- **Rentals** – which item, how many days, and when it went out and came back
- **Stock movements** – every time stock goes up or down, who did it and when
- **Promotions** – sales on a category for certain dates, and bundle deals
- **Appointments and alterations** – fittings and tailoring jobs
- **Shifts** – when staff clock in and out
- **Activity log** – a record of who did what

Customers move up a loyalty tier as they collect points: Member (under 500), Silver (500+), Gold (1,500+) and VIP (3,000+).

The site can run in two modes. In development mode it loads some sample products, accounts and orders so we could test. In production mode the shop starts empty and the owner creates the first admin account.

## Screenshots

**Login page**

<img src="images/login.png" width="300">

**POS checkout (seller)**

![POS checkout](images/seller-pos.png)

It also works on phone:

<img src="images/seller-pos-mobile.png" width="300">

**Reports (admin)** – net sales, gross profit, VAT, rental revenue and daily sales, with export to CSV

<img src="images/admin-reports.png" width="300">

## Technologies

- HTML, CSS and JavaScript
- Three.js (for the 3D animation on the login page)
- Google Fonts – Plus Jakarta Sans
- PHP and MySQL (`api/store.php`) to save data on the server, so every device sees the same data
- localStorage as a backup, if the server store isn't there the data stays in that browser only
- Hosted for free on InfinityFree, and also on GitHub Pages (GitHub Pages can't run PHP, so there the data stays in the browser)

## Setup

You can just use the live site. If you want to run it on your computer:

1. Clone this repo
   ```
   git clone https://github.com/MrPhanun/lor-de-cambodge.git
   ```
2. Open `js/config.js` and pick the mode. Use `'development'` if you want sample data:
   ```js
   window.APP_CONFIG = { ENV: 'development', STORE: 'auto' };
   ```
3. If you want the shared server store, set up a MySQL database and add its details in `api/store.php`. If you skip this, the data just stays in your browser.
4. Start a local server in the project folder
   ```
   php -S localhost:8000
   ```
5. Go to `http://localhost:8000` in your browser

To put it online, upload all the files to any host that supports PHP.

## Approach

We used the Data Analysis Lifecycle to plan the project:

1. **Discovery** – We looked at how a formalwear shop works every day and what problems come from keeping records on paper.
2. **Data preparation** – We planned what data we need (products and sizes, users, orders, rentals, stock and so on) and made some sample data to test with.
3. **Model planning** – We wrote down the rules of the shop, for example what each role is allowed to do, the discount limit for each staff, how rental price is counted by days, loyalty tiers, and locking an account for 15 minutes after 5 wrong passwords.
4. **Model building** – We built separate pages for clients, sellers and admins. We first had a Node and SQL backend, but later moved the logic into JavaScript so it runs in the browser.
5. **Communicate results** – Managers can see reports on sales, stock, staff and promotions. We also wrote a project report and gave a presentation.
6. **Operationalize** – We put the site online in production mode.

One thing to be honest about: the data can be saved on the server, but the rules and permission checks still run in the browser. So they are not really secure, and for a real shop we would need to move them to the server too.

## Status

The site is finished and online. We presented the project on 05/11/2026.

Things we'd like to add later:

- move the rules and permission checks to the server
- online payment
- Khmer and French language
- more charts in the reports

## Credits

Made by Department of Computer Science

- Phearum Phanun

Thank you for reviewing.
