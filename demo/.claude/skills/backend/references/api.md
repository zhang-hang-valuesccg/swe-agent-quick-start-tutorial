## APIs

- `GET /approve`: return the approval results
  - Request:
    ```json
    {
      "price": "number",
      "category": "string"
    }
    ```
  - Response:
    ```json
    {
      "approved": "boolean",
      "message": "string"
    }
    ```