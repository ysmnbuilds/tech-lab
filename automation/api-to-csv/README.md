# API to CSV

A basic n8n workflow that retrieves, transforms, filters, and exports data from a public REST API.

## Workflow

1. **Manual Trigger** – starts the workflow manually.
2. **HTTP Request** – retrieves user data from JSONPlaceholder.
3. **Edit Fields** – extracts the name, email, and company name.
4. **Filter** – keeps users whose email addresses end with `.biz`.
5. **Convert to File** – exports the filtered data as a semicolon-delimited CSV file.

## Technologies

- n8n
- REST API
- JSON
- CSV

## How to Run

1. Import `api-to-csv.json` into n8n.
2. Execute the workflow manually.
3. Download the generated CSV file.

## Learning Outcomes

- Making HTTP requests
- Mapping and transforming JSON data
- Accessing nested objects using expressions
- Filtering data based on conditions
- Generating CSV files compatible with Finnish Excel settings

## Data Source

[JSONPlaceholder](https://jsonplaceholder.typicode.com/)
