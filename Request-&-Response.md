### `AppExpressResponse` Methods

The `AppExpressResponse` object provides several methods to manage the HTTP responses effectively:

| Method                                   | Description                                                      | Default Values                             |
|------------------------------------------|------------------------------------------------------------------|--------------------------------------------|
| `empty()`                                | Return no content.                                               | NA                                         |
| `redirect(url)`                          | Redirect to a specified URL. Use complete URL including schemes. | NA                                         |
| `text(message, statusCode, contentType)` | Return a plain text response.                                    | statusCode: 200, contentType: 'text/plain' |
| `json(object, statusCode)`               | Return a JSON object.                                            | statusCode: 200                            |
| `binary(contentOrPath, statusCode, contentType)`         | Return HTML content.                                             | statusCode: 200, contentType: 'text/plain'                            |
| `render(filePath, options, statusCode)`  | Render the file with given options for the view engine.          | options: {}, statusCode: 200               |
| `setHeaders(headers)`                    | Add custom headers to the response.                              | NA                                         |
| `clearHeaders()`                         | Clears all the custom headers.                                   | NA                                         |

### `AppExpressRequest` Methods

The `AppExpressRequest` object allows access to incoming HTTP request data:

| Property/Method              | Description                                                  | Type    |
|------------------------------|--------------------------------------------------------------|---------|
| `bodyText`                   | Raw body as a string.                                        | String  |
| `bodyJson`                   | Parsed body as JSON.                                         | JSON    |
| `bodyBinary`                 | Binary content if available.                                 | Buffer  |
| `headers`                    | HTTP request headers.                                        | JSON    |
| `scheme`                     | URL scheme (e.g., http or https).                            | String  |
| `method`                     | HTTP method (e.g., GET, POST).                               | String  |
| `url`                        | Full URL of the request.                                     | String  |
| `host`                       | Hostname from the URL.                                       | String  |
| `port`                       | Port number from the URL.                                    | Integer |
| `path`                       | Path component of the URL.                                   | String  |
| `queryString`                | Raw query string from the URL.                               | String  |
| `params`                     | URL parameters as JSON.                                      | JSON    |
| `query`                      | Query parameters as JSON.                                    | JSON    |
| `triggeredType`              | Type of function trigger.                                    | String  |
| `events`                     | Event mapping based on the event type.                       | JSON    |
| `eventType`                  | Specific form of the parsed event type.                      | String  |
| `retrieve(type, identifier)` | Retrieves an instance based on type and optional identifier. | T       |