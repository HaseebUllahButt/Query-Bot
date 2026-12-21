# Query-Bot

Ask a question about a SQL schema and review the query Gemini suggests. Save a history for each schema. Optionally run a reviewed query against a local MySQL test database.

## Example

Save this table definition as `orders.sql` and upload it in **Schemas**.

```sql
CREATE TABLE orders (
  id INT PRIMARY KEY,
  city VARCHAR(80),
  total DECIMAL(10, 2)
);
```

Select the schema and ask **“How much did customers spend in each city?”** A matching query would be:

```sql
SELECT city, SUM(total) AS total_spent
FROM orders
GROUP BY city
ORDER BY total_spent DESC;
```

Uploading a schema describes the tables. It does not create them in MySQL. You can review SQL without connecting the driver.

## Run locally

Use Node.js, npm and a local MongoDB instance. The backend defaults to `mongodb://localhost:27017/querybot`. Set `MONGODB_URI` in the server environment to change it.

**Before starting**, configure [the Gemini service](Backend-API/services/llmService.ts) to read your own key from a server environment variable. It currently uses a literal value. Check that your account supports the selected model. Use sample schemas because the service sends the schema and question to Gemini and logs query details.

Start each app in its own terminal from the repository root.

```sh
cd Backend-API
npm ci
npm run dev
```

```sh
cd Frontend-Web
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000), sign up and try the example. The web app expects the Express API on port 5000.

<details>
<summary>Optional MySQL driver</summary>

Use a disposable database with a read-only user. Review each query first. The driver can commit changes if the account permits writes.

Install Python with Tkinter and start MySQL. Run the desktop driver in a third terminal.

```sh
cd Driver-API
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

Connect from the query screen with the local MySQL user, password and server port. The driver listens at `ws://localhost:7878`. Use a database-qualified table name if no database is selected. Close the driver when finished.

</details>

## Code

[Web app](Frontend-Web) · [API routes](Backend-API/routes) · [Schema parser](Backend-API/utils/schemaParser.ts) · [MySQL driver](Driver-API/main.py)

Contributions are welcome through issues and pull requests. The original project README lists the MIT license.
