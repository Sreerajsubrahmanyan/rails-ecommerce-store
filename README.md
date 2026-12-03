# Store App

A Ruby on Rails learning project that models a small online shop, from browsing products to placing an order.

## Features

- Browse products and filter by category or price range
- Search the product catalog
- Register and sign in with Devise
- Add products to a cart and create orders
- Like products and view liked items

## Built with

- Ruby 3.4.1
- Ruby on Rails 8.0
- SQLite
- Devise authentication
- Bootstrap 5, Sass, and Hotwire

## Run locally

Prerequisites: Ruby 3.4.1 and Bundler.

```sh
git clone https://github.com/Sreerajsubrahmanyan/Project_Store_App.git
cd Project_Store_App
bin/setup --skip-server
bin/rails db:seed
bin/dev
```

Open <http://localhost:3000>. The setup script installs dependencies and prepares the SQLite database. The seed task adds or updates the sample products and can be run more than once without deleting other products.

Run the tests with:

```sh
bin/rails test
```

## Learning notes

This project explores authentication, associations, filtering, carts, likes, and order creation in Rails. It is a learning project rather than a production commerce service. Product image URLs in the sample catalog depend on third-party hosts.

