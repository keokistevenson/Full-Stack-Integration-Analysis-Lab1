# Written Reflection

## CORS Explained: In your own words, explain what a CORS error is and why it occurs in a typical MERN stack application with separate client and server repositories. Describe two different strategies a developer could use to resolve CORS issues during local development.

A CORS (Cross-Origin Resource Sharing) error happens when a browser blocks a frontend application from making requests to a backend that is running on a different origin. An origin consists of the protocol, domain, and port number. In the material, the React frontend was running on localhost:5173 while the Express backend was running on localhost:8080. Even though both used localhost, the different ports made them different origins, so the browser blocked the request.

This commonly occurs in MERN stack applications because the React client and Express server are often developed in separate repositories and run on separate development servers. The browser treats these as separate origins and enforces security restrictions to prevent unauthorized cross-origin requests.

Two strategies developers can use to resolve CORS issues during local development are using a development proxy and configuring CORS middleware on the backend, The video demonstrated configuring a proxy in Vite so requests beginning with /api are forwarded to the Express backend. This allows the browser to think the requests are staying on the same origin while the dev server secretly forwards them to the backend. This avoids CORS problems without needing extensive backend configuration.

The other strategy  is using Express CORS middleware such as app.use(cors()). This tells the browser which frontend origins are permitted to access the API. The article also discussed properly handling preflight OPTIONS requests and credential settings when using cookies or authentication.

## Environment Management: Why is it considered a bad practice to hardcode API URLs directly into client-side React code? Explain how environment variables (.env files) help solve this on both the client (REACT_APP_...) and server (dotenv package).

Hardcoding API URLs directly into React code is considered bad practice because the API location often changes between development and production environments. For example, during development the API may run on something like http://localhost:8080. but in production it may use a real domain. If URLs are hardcoded throughout the application, developers must manually change code for each environment, increasing the risk of mistakes and making deployments harder to manage. Environment variables solve this problem by storing configuration values outside the source code. This allows the application to dynamically use different API URLs depending on the environment. On the server side, the dotenv package is used to load environment variables from a .env file into process.env. This is important for storing sensitive information like database connection strings, API keys, JWT secrets, and server ports without exposing them directly in source code.



## Data Fetching Trade-offs: The lessons covered both the native fetch API and the axios library for making API requests. Based on the resources and your own understanding, describe one key advantage of using axios over fetch for a complex application.

One major advantage of using axios over the native fetch API in a complex application is that axios automatically handles JSON data conversion and provides better built-in error handling.With fetch, developers typically must manually convert responses to JSON. and also manually check for HTTP errors because fetch does not reject the promise for failed status codes like 404 or 500. Axios simplifies this process. Axios automatically parses JSON responses and treats many HTTP failures as rejected promises, which simplifies error handling in larger applications. 
The video we were provided the guy used axios to retrieve users from the Express backend because it provides a cleaner syntax and reduces repetitive boilerplate code when making API requests.