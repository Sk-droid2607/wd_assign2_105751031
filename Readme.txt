Blossom Table - Restaurant Discovery and Reservation Website

Student Name: Sahasra Rao Kodhati
Student ID: 105751031
Unit: COS10005 Web Development
Assignment: Assignment 2

Project Overview

Blossom Table is a soft aesthetic restaurant discovery and reservation website designed for users looking for pretty Melbourne cafes and restaurants. The design uses a warm pink, cream and brown colour palette to create a calm cafe-style look. The website includes rounded cards, soft shadows, floral details, a custom logo image, and clear navigation across all pages.

The website is aimed at students, couples, families, tourists and professionals who want to browse restaurants, compare prices, receive simple recommendations and reserve a table online.

Website Pages

index.html
The home page introduces Blossom Table and explains the main features of the website. It includes a logo header, navigation bar, welcome section, call-to-action buttons, and three feature cards for discovery, recommendations and reservations.

restaurants.html
This page displays six Melbourne restaurant options in card layouts. Each restaurant card includes an image, cuisine type, menu highlights, average price, deposit amount and a short description. The page continues the soft cafe design using rounded cards, warm colours and small decorative details.

recommend.html
This page contains a recommendation form where users choose dietary preference, budget and dining purpose. JavaScript checks these selections and displays a matching restaurant result. The result includes the restaurant name, cuisine type and a link to the reservation page.

register.html
This page allows users to create an account. The form includes username, email, phone number, password, confirm password, gender, dietary preferences and country/region. JavaScript validation displays error messages beside fields if the entered information is invalid.

reservation.html
This page lets users reserve a table. It includes customer details, restaurant selection, date and time, number of people, special requests, deposit amount, payment method, voucher/card details and billing email. The deposit amount changes depending on the selected restaurant.

bill.html
This optional bonus page estimates a restaurant bill. It uses the restaurant average price, number of guests, desserts and drinks to calculate an estimated total.

Design Features

The website uses an external CSS file, css/style.css, for all styling. The design is based on a soft restaurant/cafe aesthetic with cream backgrounds, pink highlights and dark brown text. Headings use a serif font to give the site a more elegant feeling, while the main text remains simple and easy to read.

The layout uses cards, grids, rounded corners and shadows to make the restaurant information easy to scan. Buttons use the dark brown and pink colour theme. Forms are styled with matching borders, rounded fields and clear spacing so they are easier to complete.

The website also includes responsive styling so the layout changes on tablet and mobile screens.

JavaScript Features

The JavaScript file, js/script.js, stores restaurant information in an array. This includes each restaurant’s id, name, cuisine, deposit amount, average price, dietary category, dining purpose and budget level.

The recommendation page uses JavaScript to compare the user’s selected diet, budget and dining purpose with the restaurant data. It first searches for an exact match. If no exact match is available, it finds a close match using one or more matching preferences.

The registration page uses JavaScript validation to check username, email, phone number, password strength, confirm password, gender, dietary preference and country/region.

The reservation page uses JavaScript to update the deposit amount, show voucher or card fields depending on the selected payment method, copy the reservation email to the billing email field, and validate the reservation form.

The bill page uses JavaScript to update the estimated total whenever the user changes the restaurant, number of guests, desserts or drinks.

Known Issues or Limitations

This website is a front-end assignment only and does not use a real database or login system.
The credit card validation only checks the number length and format. It does not process real payments.
The bill calculator gives an estimated total only.
Restaurant information and prices are used for educational purposes and may not match current restaurant menus exactly.

References:

Restaurants page links:

Restaurant1 (Moby 3143 official website): https://www.moby3143.com.au/
Restaurant2 (Flovie Florist Cafe official website): https://flovie.com.au/
Restaurant3 (Lune Croissanterie official website): https://lunecroissanterie.com/
Restaurant4 (The Kettle Black official website): https://thekettleblack.com.au/
Restaurant5 (Higher Ground official website): https://highergroundmelbourne.com.au/
Restaurant6: (Funghi e Tartufo official website): https://www.funghietartufo.com.au/


Images used:
images/lillogo.jpg - https://i.pinimg.com/originals/0d/68/b0/0d68b0919f5f51d683fa49aa06555f02.jpg

images/logo.jpg - https://i.pinimg.com/originals/d8/52/72/d85272cf9023831ef8f56dd411b7b6ff.jpg

images/restaurant1.jpeg - https://cdn.concreteplayground.com/content/uploads/2016/11/Moby-Armadale-Jo-Rittey-01-2880x1620.jpeg

images/restaurant2.webp - https://resizer.otstatic.com/v3/photos/32259457-1?width=1280&height=720&webp=true

images/restaurant3.jpg - https://cdn.concreteplayground.com/content/uploads/2018/10/LuneCBD-MarcieRaw11-2880x1620.jpg

images/restaurant4.jpg - https://thekettleblack.com.au/kettle-black-assets/KB_5.jpg

images/restaurant5.jpg - https://highergroundmelbourne.com.au/static/7672e0fe926d142d1828c603f3f61e54/ab930/banner-7.jpg

images/restaurant6.jpg - https://cdn.concreteplayground.com/content/uploads/2022/03/Funghi-e-Tartufo-platter-supplied.jpg

Restaurant information:
Restaurant names, menu examples and prices are based on publicly available restaurant information and are used for educational purposes. Exact menu items and prices may vary. 

GitHub link:

https://github.com/SK26dotc/wd_assign2_105751031