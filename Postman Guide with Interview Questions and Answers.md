# Postman Guide with Interview Questions and Answers

*A practical guide to API testing with Postman, from first request to automation in CI, followed by interview questions with model answers.*

## 1. What is Postman?

Postman is a platform for designing, testing, documenting and automating APIs. You build requests in a friendly interface, inspect responses, write JavaScript tests, organise work into collections and run them manually, in bulk, or from the command line and CI.

**Typical uses**

- Manual exploration of REST, SOAP, GraphQL and WebSocket APIs.
- Automated functional and regression API tests.
- Mock servers and API documentation.
- Monitoring API health on a schedule.
- Team collaboration through shared workspaces.

## 2. Core Building Blocks

| Concept | Meaning |
| --- | --- |
| Request | A single API call: method, URL, headers, params, body, auth |
| Collection | A group of requests (and folders) that belong together |
| Folder | A sub-group inside a collection |
| Environment | A set of variables for a target system (dev, qa, prod) |
| Global variables | Variables available across all collections in a workspace |
| Collection variables | Variables scoped to one collection |
| Workspace | A shared or personal space for collections, environments and APIs |
| Mock server | Simulated API that returns example responses |
| Monitor | A scheduled run of a collection from Postman's cloud |

## 3. Making Requests

**HTTP methods**: GET (read), POST (create), PUT (replace), PATCH (partial update), DELETE (remove), HEAD and OPTIONS.

A request has these parts:

- **URL and query params**: `https://api.example.com/users?page=2`
- **Path variables**: `/users/:id`
- **Headers**: `Content-Type: application/json`, `Authorization: Bearer <token>`
- **Body**: raw JSON, form-data (file uploads), x-www-form-urlencoded, binary, GraphQL
- **Authorization**: No Auth, Basic, Bearer Token, API Key, OAuth 2.0, Digest, AWS Signature and others

**Reading the response**: status code, time, size, body (Pretty, Raw, Preview), headers and cookies.

**HTTP status codes to know**

| Range | Meaning | Examples |
| --- | --- | --- |
| 2xx | Success | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirect | 301, 302, 304 |
| 4xx | Client error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 429 Too Many Requests |
| 5xx | Server error | 500, 502, 503, 504 |

## 4. Variables and Environments

Use double curly braces to reference a variable: `{{baseUrl}}/users/{{userId}}`.

**Scope precedence (narrowest wins)**: local, data (from a runner file), environment, collection, global.

Set and read variables in scripts:

```javascript
pm.environment.set("token", jsonData.access_token);
pm.collectionVariables.set("userId", jsonData.id);
pm.globals.set("runId", Date.now());

let t = pm.environment.get("token");
pm.environment.unset("token");
```

Postman also provides dynamic variables such as `{{$guid}}`, `{{$timestamp}}`, `{{$randomEmail}}` and `{{$randomInt}}`.

## 5. Scripts: Pre-request and Tests

Scripts are JavaScript and can be attached at request, folder or collection level. The execution order is collection, folder, request for pre-request scripts, and the same for tests after the response arrives.

**Pre-request script example** (generate data before sending):

```javascript
pm.variables.set("email", "user" + Date.now() + "@test.com");
```

**Test script examples** (the `Tests` tab):

```javascript
const json = pm.response.json();

pm.test("Status is 200", () => {
  pm.response.to.have.status(200);
});

pm.test("Response time under 800 ms", () => {
  pm.expect(pm.response.responseTime).to.be.below(800);
});

pm.test("Content-Type is JSON", () => {
  pm.response.to.have.header("Content-Type", /application\/json/);
});

pm.test("Body has expected fields", () => {
  pm.expect(json).to.have.property("id");
  pm.expect(json.name).to.eql("Asha");
  pm.expect(json.roles).to.be.an("array").that.is.not.empty;
});

// Save value for the next request
pm.environment.set("userId", json.id);
```

**Schema validation**

```javascript
const schema = {
  type: "object",
  required: ["id", "name"],
  properties: { id: { type: "integer" }, name: { type: "string" } }
};
pm.test("Schema is valid", () => {
  pm.response.to.have.jsonSchema(schema);
});
```

**Controlling flow**: `postman.setNextRequest("Request Name")` jumps to another request in a collection run, and `postman.setNextRequest(null)` stops the run. Newer Postman versions also offer `pm.execution.setNextRequest`.

## 6. Authentication Cheat Sheet

- **Basic Auth**: username and password sent base64-encoded in the Authorization header.
- **Bearer Token**: `Authorization: Bearer <token>`, typically a JWT.
- **API Key**: a key sent in a header or query string.
- **OAuth 2.0**: Postman can fetch, store and refresh tokens (authorization code, client credentials, password and implicit grants).
- **Chained login**: call a login request first, store the token in an environment variable from the Tests tab, and reference it as `{{token}}` in later requests. Setting auth at collection level lets every request inherit it.

## 7. Collection Runner and Data-Driven Testing

The **Collection Runner** executes all requests in order with a chosen environment, iteration count and delay. For **data-driven testing**, upload a CSV or JSON file; each row becomes one iteration, and column names are available as variables (`{{username}}`) or through `pm.iterationData.get("username")`.

Sample CSV:

```
username,password,expectedStatus
validUser,Pass@123,200
validUser,wrong,401
,Pass@123,400
```

## 8. Newman: Postman on the Command Line

Newman is the CLI runner for collections and is how you run Postman tests in CI.

```
npm install -g newman
npm install -g newman-reporter-htmlextra

newman run MyCollection.json \
  -e qa.environment.json \
  -d data.csv \
  -r cli,htmlextra \
  --reporter-htmlextra-export report.html
```

Useful flags: `-n` (iterations), `--delay-request`, `--folder`, `--bail` (stop on first failure), `--timeout-request`, `--insecure`.

In Jenkins or GitHub Actions, add a step that installs Newman and runs the exported collection; a non-zero exit code on failure fails the build.

## 9. Mock Servers, Monitors and Documentation

- **Mock server**: create from a collection that has saved example responses; front-end teams can build against it before the backend exists.
- **Monitor**: schedule a collection to run hourly or daily from the cloud, with email or Slack alerts on failure.
- **Documentation**: Postman auto-generates API documentation from collections, which you can publish.

## 10. Best Practices

- Keep one collection per API or service, organised into folders by feature.
- Never hard-code URLs or secrets; use environments and the secret variable type.
- Write at least a status code, response time and key-field assertion for every request.
- Make requests independent where possible, or clearly chain them with variables.
- Clean up created test data at the end of a run.
- Put shared logic (such as token refresh) in collection-level scripts.
- Version-control exported collections and run them through Newman in CI.
- Use meaningful names for requests and tests so reports are readable.

## 11. Troubleshooting

| Problem | Likely cause |
| --- | --- |
| 401 Unauthorized | Missing or expired token, wrong auth type, wrong environment |
| 403 Forbidden | Valid user, but lacks permission |
| 404 Not Found | Wrong URL, path variable not set, wrong base URL |
| 415 Unsupported Media Type | Missing or wrong `Content-Type` header |
| Variable shows as `{{name}}` in the request | Variable not defined or wrong environment selected |
| SSL error | Self-signed certificate; disable SSL verification in settings for testing |
| Tests pass locally but fail in Newman | Different environment file, missing data file, or reliance on a global that was not exported |

## 12. Interview Questions and Answers

**Q1. What is Postman and why is it used?** Postman is an API platform for building, testing, documenting and automating APIs. It lets testers send requests, validate responses with scripts, organise tests in collections and run them in bulk or in CI.

**Q2. What is a collection?** A collection is an organised set of saved requests, optionally in folders, that can share variables, authorization and scripts. It can be exported as JSON and run with the Collection Runner or Newman.

**Q3. What is an environment and why use it?** An environment is a set of key-value variables for a target system such as dev, QA or production. Switching environments lets you run the same requests against different servers without editing them.

**Q4. Explain variable scopes in Postman.** From narrowest to broadest: local, data, environment, collection and global. When the same name exists at several levels, the narrowest scope wins.

**Q5. Difference between PUT and PATCH?** PUT replaces the whole resource and is idempotent. PATCH changes only specified fields.

**Q6. Difference between PUT and POST?** POST usually creates a new resource and is not idempotent; repeating it may create duplicates. PUT creates or replaces a resource at a known URL and is idempotent.

**Q7. What does idempotent mean?** Repeating the same request has the same effect as sending it once. GET, PUT and DELETE are idempotent; POST is not.

**Q8. Difference between 401 and 403?** 401 means the client is not authenticated (missing or invalid credentials). 403 means the client is authenticated but not allowed to access the resource.

**Q9. How do you write tests in Postman?** In the Tests tab using JavaScript and the `pm` object, for example `pm.test("Status is 200", () => pm.response.to.have.status(200));`, combined with Chai-style `pm.expect` assertions.

**Q10. What is the difference between pre-request scripts and tests?** Pre-request scripts run before the request is sent, to prepare data, tokens or variables. Test scripts run after the response arrives, to validate it and store values for later requests.

**Q11. How do you pass data from one request to another?** Extract a value from the response in the Tests tab and save it with `pm.environment.set` or `pm.collectionVariables.set`, then reference it as `{{variableName}}` in the next request.

**Q12. How do you handle authentication tokens that expire?** Create a login or token request, store the token in a variable, and either run it first in the collection or add a collection-level pre-request script that refreshes the token when it is missing or expired.

**Q13. How do you do data-driven testing?** Use the Collection Runner (or Newman `-d`) with a CSV or JSON data file. Each row is one iteration, and values are read with `{{column}}` or `pm.iterationData.get()`.

**Q14. What is Newman?** Newman is the command-line collection runner for Postman. It runs exported collections and environments, produces reports (cli, junit, html) and integrates with CI tools like Jenkins, GitLab and GitHub Actions.

**Q15. How do you integrate Postman tests with CI/CD?** Export the collection and environment (or use the Postman API), install Newman in the pipeline, run `newman run` with a reporter such as junit, and publish the report. The build fails automatically when assertions fail.

**Q16. What are mock servers?** Simulated endpoints that return predefined example responses from a collection. They allow front-end or dependent teams to work before the real API is ready.

**Q17. How do you validate a JSON response schema?** Use `pm.response.to.have.jsonSchema(schema)` with a JSON Schema object, or the Tv4/Ajv libraries available in the sandbox.

**Q18. How do you upload a file?** Choose Body, then form-data, set the key type to File and select the file. The `Content-Type` is set to multipart/form-data automatically.

**Q19. How would you test a negative scenario?** Send invalid input, missing mandatory fields, wrong data types, expired tokens or unauthorised users, and assert the correct 4xx status code and error message in the body.

**Q20. How do you test API performance in Postman?** Assert `pm.response.responseTime` against a limit for basic checks. For real load testing, use a dedicated tool such as JMeter or k6, since Postman is not designed for large-scale load.

**Q21. What are the differences between Postman and other tools like SoapUI or REST Assured?** Postman is GUI-first with a low learning curve and good collaboration features. REST Assured is a Java library that suits teams wanting API tests inside their code base and build. SoapUI is strong for SOAP and WSDL-based services.

**Q22. How do you handle dynamic values like timestamps or random emails?** Use Postman dynamic variables such as `{{$timestamp}}` and `{{$randomEmail}}`, or generate values in a pre-request script and store them in variables.

**Q23. How do you store sensitive data such as passwords?** Use environment variables of type secret, keep real values out of exported collections, and use a vault or CI secrets for pipelines.

**Q24. What is the difference between `pm.response.json()` and `JSON.parse(responseBody)`?** Both parse the body. `pm.response.json()` is the recommended modern API; `responseBody` is a legacy variable.

**Q25. A request works in the browser but fails in Postman. What do you check?** Headers (especially cookies, `Authorization`, `User-Agent`, `Origin`), the exact URL and method, proxy and SSL settings, body format and any CSRF or session tokens the browser sends automatically.

## 13. Quick Revision Checklist

- Know every HTTP method, idempotency and the main status codes.
- Be able to write a test script with status, time, header, body and schema checks.
- Explain variable scopes and how to chain requests.
- Know data-driven runs and the Newman command with reporters.
- Be ready to describe a real API testing scenario end to end, including negative tests.
