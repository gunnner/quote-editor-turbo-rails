## Quote Editor

Quote Editor is a small Rails 8 application that helps manage quotes composed of dated line items. Each quote belongs to a company and is split into one or more **line item dates**, and each date contains multiple **line items** (name, quantity, unit price, description). The UI uses Hotwire (Turbo + Stimulus) to create and edit quotes inline without full page reloads.

### Tech stack

- **Framework**: Ruby on Rails 8.1
- **Database**: PostgreSQL
- **Auth**: Devise
- **Frontend**: Hotwire (turbo-rails, stimulus-rails), simple_form

### Setup

1. **Install dependencies**

```bash
bundle install
bin/rails db:prepare
```

If this is a fresh database, `db:prepare` will create, migrate and seed it (if seeds are present).

2. **Install JavaScript & CSS tooling**

Depending on your local setup you may also need:

```bash
bin/rails javascript:install
bin/rails css:install
```

3. **Run the development server**

```bash
bin/rails server
```

Then open `http://localhost:3000` in your browser.

### Main domain concepts

- **Company** – owns many quotes and users.
- **Quote** – top–level entity shown on the quotes screen; has many `line_item_dates` and through them many `line_items`. Exposes `total_price`.
- **LineItemDate** – a specific date within a quote. Holds many `line_items` and enforces date uniqueness per quote.
- **LineItem** – a single item on a given date (name, description, quantity, unit price) and exposes `total_price`.

### Hotwire behaviour

The quotes show page uses Turbo Frames and Turbo Streams to:

- create and edit **line item dates** inline without leaving the quote show page;
- create, edit and delete **line items** per date inline, while keeping the overall quote total updated in real time.

You can look at the views under `app/views/quotes`, `app/views/line_item_dates`, and `app/views/line_items` for concrete examples of Turbo usage.

### Tests

To run the full test suite (including system tests with Capybara):

```bash
bin/rails test:all
```

You can also run individual test files, for example:

```bash
bin/rails test test/system/line_item_dates_test.rb
bin/rails test test/system/line_items_test.rb
```
