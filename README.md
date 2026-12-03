# Rails E-Commerce Store

A Ruby on Rails storefront project that demonstrates a typical shopping flow: discover products, manage a cart, and place orders.

## Features

- Browse products and filter by category or price range
- Search the product catalog
- Create an account and sign in with Devise
- Add products to a cart and place orders
- Save favorite products and view liked items

## Tech stack

- Ruby 3.4.1 and Rails 8.0
- SQLite
- Devise for authentication
- Bootstrap 5, Sass, and Hotwire

## Run locally

Prerequisites: Ruby 3.4.1 and Bundler.

```sh
git clone https://github.com/Sreerajsubrahmanyan/rails-ecommerce-store.git
cd rails-ecommerce-store
bin/setup --skip-server
bin/rails db:seed
bin/dev
```

Open [http://localhost:3000](http://localhost:3000). The setup script installs dependencies and prepares the SQLite database. The seed command loads the sample catalog and can be run again to refresh the sample products.

## Project scope

This is a learning project exploring Rails authentication, associations, product filtering, carts, favorites, and order creation. It is intended as a portfolio and learning example, not as a production commerce service.
