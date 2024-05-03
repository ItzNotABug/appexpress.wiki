1. Capture URL Parameters like Express like this -

    ```javascript
    // Parameterized route
    appExpress.get('/user/:id/:transactionID', async (request, response) => {
      const { id, transactionID } = request.params;

      // perform some validation here
      const billing = new BillingClient();
      const result = await billing.verify(id, transactionID);

      response.send(result.message);
    });

2. Get `body` contents for a `POST` request like this -

    ```javascript
    appExpress.post('/verify', (request, response) => {
      const { sourceKey } = request.body;

      // perform some checks
      response.json({ status: 'ok' });
    });

3. Use a standard `*` for a particular method like this -
    ```javascript
    // Wildcard route for 404 errors
    appExpress.get('*', (_, response) => response.send('404 Not Found'));
    ```