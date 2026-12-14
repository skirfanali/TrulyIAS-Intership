# PingOne DaVinci – Study Notes

## 1. Introduction to PingOne DaVinci

**PingOne DaVinci** is an identity orchestration platform from Ping Identity. It helps organizations design and execute identity and access management (IAM) journeys, such as:

- User registration and account creation
- Login and authentication
- Multi-factor authentication (MFA)
- Password reset and account recovery
- Social login
- Identity verification
- Risk checks and authorization

DaVinci uses a visual, low-code flow designer. Instead of writing the complete authentication journey as one large application, we connect reusable steps called **nodes** using connectors and logical operators.

### What does orchestration mean?

Orchestration means coordinating multiple services and steps to complete one process.

**Example – Login with MFA:**

1. User enters a username and password.
2. DaVinci validates the credentials using an identity provider or directory.
3. DaVinci checks whether MFA is required.
4. If required, it sends an OTP or starts a push authentication.
5. DaVinci checks the MFA result.
6. If successful, the flow continues; otherwise, it displays an error.
7. The flow returns the result to the application or identity platform.

DaVinci coordinates these steps. It does not mean that every service is built inside DaVinci; connectors allow it to communicate with other systems.

### Important terms

| Term | Meaning |
|---|---|
| Flow | The complete user journey or business process |
| Node | One step or task in a flow |
| Connector | An integration that provides functionality to a flow |
| Capability | A particular action provided by a connector |
| Connection / connector instance | A configured instance of a connector, often containing endpoint or account settings |
| Logical operator | Controls which node runs next |
| Variable | Stores data that can be used by nodes and conditions |
| Application | The application configuration used to launch or execute flows |
| Flow policy | Controls which flow is used and under what conditions |
| UI Studio | Creates reusable HTML UI templates for use in flows |

---

## 2. Connectors

### What is a connector?

A **connector** is an integration component that allows DaVinci to communicate with another service or perform a particular task.

Connectors provide capabilities. When building a flow, we select a connector instance and then select the capability we need. The selected capability becomes a node in the flow.

**Example:**
- Connector: HTTP
- Capability: Custom HTML Template
- Purpose: Display a custom login or information page.

Another example:
- Connector: LDAP
- Capability: Search or retrieve directory information
- Purpose: Look up a user in an LDAP directory.

### Why do we use connectors?

- Connect DaVinci to Ping products and third-party applications.
- Reuse configured connections rather than entering connection details for every node.
- Perform API calls, authentication, directory lookups, notifications and other tasks.
- Build complex journeys from smaller reusable steps.

### Connector instances

A connector can have one or more configured instances.

For example, an organization might configure:
- `Salesforce-Test`
- `Salesforce-Production`

Both use the Salesforce connector, but each instance points to a different environment.

**Important:** If a connector instance is updated, nodes using that instance can use the updated configuration. Nodes using a separate instance are not affected.

### Common core connectors

| Connector | Main purpose |
|---|---|
| HTTP | Display custom HTML pages, create messages and make REST API calls |
| Functions | Apply logical conditions and branch the flow |
| Variable | Store and retrieve values |
| Form | Display branded forms using PingOne Forms |
| LDAP | Access information in an LDAP directory |
| OIDC & OAuth IdP | Work with OpenID Connect or OAuth identity providers |
| SAML IdP | Authenticate through a SAML identity provider |
| Token Management | Create/read JWTs and manage OIDC redirects |
| Code Snippet | Reuse custom JavaScript code |
| Cookie | Set and retrieve cookies |
| Challenge | Pause or continue a flow based on an external event or transaction status |
| Flow Conductor | Coordinate external events and invoke subflows |
| Screen | Display UI and collect information |
| Error Message | Display customized error messages |
| Flow Analytics | Record flow outcome information for analytics |

Other Ping and third-party connectors are available, depending on the environment and integrations configured.

### Connector vs. capability vs. node

- **Connector:** The integration or tool.
- **Capability:** The action/function offered by that connector.
- **Node:** The actual step placed on the flow canvas using that capability.

Example:

`HTTP connector → Custom HTML Template capability → HTTP node in the flow`

---

## 3. Flows

### What is a flow?

A **flow** is a sequence of connected steps that represents a user journey or business process. A flow is made up of nodes and logical operators.

Examples:
- Registration flow
- Login flow
- Forgot-password flow
- MFA flow
- User verification flow

### Main parts of a flow

**1. Nodes**

A node performs one task. It can:
- Display a page to the user.
- Collect user input.
- Call an API.
- Read or update a variable.
- Authenticate a user.
- Send a notification.
- Check a condition.

A node is created by choosing a connector and one of its capabilities.

**2. Logical operators**

Logical operators determine which node or nodes run next.

| Operator | Meaning |
|---|---|
| If All True | Continue when all incoming nodes complete successfully |
| If Any True | Continue when at least one incoming node completes successfully |
| If All False | Continue when all incoming nodes fail |
| If Any False | Continue when at least one incoming node fails |
| All Triggers Complete | Continue after all incoming nodes finish, whether successful or not |
| Any Trigger Completes | Continue when any incoming node finishes, whether successful or not |

**3. Branching**

Branching means the flow can take different paths depending on a condition.

Example:
- If the user is an employee → continue with employee verification.
- If the user is a contractor → continue with contractor verification.
- Otherwise → show an access-denied message.

**4. Parallel execution**

A flow can have more than one branch active. For example, after a registration step, one branch may send an email while another branch records an audit event.

### Simple login flow example

```text
Start
  |
Collect username and password
  |
Validate credentials
  |
  +---- Success ----> Check MFA requirement
  |                       |
  |                       +---- MFA required ----> Verify OTP
  |                       |                           |
  |                       |                         Success
  |                       |
  |                       +---- MFA not required
  |                                   |
  +---- Failure ----> Show error     |
                                      |
                                Complete login
```

### Typical flow-building process

1. Identify the use case and required user journey.
2. Decide how the flow will be launched (redirect, widget, API, SDK or PingFederate integration).
3. Create a flow in the DaVinci flow designer.
4. Add the required connector nodes.
5. Configure each node and map its inputs and outputs.
6. Connect nodes using logical operators.
7. Add variables and error handling where required.
8. Save and deploy the flow.
9. Test the flow with different success and failure scenarios.
10. Add the flow to the appropriate application and configure its flow policy, as required by the integration method.

---

## 4. Variables in DaVinci

### What is a variable?

A **variable** stores a value that can be read or changed while a flow runs. Variables can hold strings, numbers, Boolean values or objects.

Examples:
- `username = "irfan"`
- `isMFARequired = true`
- `attemptCount = 2`

### Why are variables used?

- Pass data from one node to another.
- Store values entered by a user.
- Store API responses.
- Make decisions using conditions.
- Share data across appropriate flows or users.

### Variable contexts

| Context | Meaning |
|---|---|
| Company | One value shared across the company/environment |
| Flow | A persistent value associated with a specific flow |
| Flow Instance | A value associated with an execution instance; can be used across flows |
| User | A separate value for each identified user |

Company variables can be configured as secret variables for sensitive values such as API keys and client secrets. Follow the platform's guidance for secret handling; do not put secrets in browser-visible HTML or JavaScript.

### Referencing variables

In supported code/configuration fields, DaVinci provides a `{}` variable picker. Common variable reference patterns include:

```text
{{global.company.variables.variableName}}
{{global.userInfo.variables.variableName}}
{{global.flow.variables.variableName}}
{{global.variables.variableName}}
```

Use the variable picker where available to avoid typing an incorrect reference.

---

## 5. UI Studio

### What is UI Studio?

**UI Studio** is used to create reusable user-interface templates that match an organization's branding and design. These templates can be used in flows through the HTTP connector's Custom HTML Template capability.

### Why use UI Studio?

- Maintain consistent branding across pages.
- Reuse a common page layout.
- Avoid recreating the same HTML structure for every flow page.
- Create a consistent user experience.

### Basic steps to create a UI template

1. Open the **UI Studio** tab.
2. Select **Add UI Template**.
3. Enter a template name.
4. Optionally enter a description.
5. Open the newly created template and select **Edit**.
6. Add HTML in the HTML tab/template field.
7. Configure form validation rules if needed.
8. Save the template.
9. In a flow, add an HTTP connector node.
10. Select **Custom HTML Template** and choose the UI Studio template as the content source/template.

**Important:** Selecting a UI Studio template in an HTTP node can overwrite work already entered in that node. Also, later edits to the node's copied HTML do not change the original UI Studio template.

---

## 6. HTTP Connector

The HTTP connector is a versatile connector used for:
- Displaying a simple HTML message.
- Creating a fully customized HTML page.
- Making REST API calls.
- Returning custom JSON responses.
- Supporting certain browser-side interactions.

Two important UI capabilities are **Custom HTML Message** and **Custom HTML Template**.

### A. Custom HTML Message

Custom HTML Message is used when a simple, prebuilt message page is sufficient.

Common uses:
- Welcome message
- Registration success
- Error message
- Confirmation message

Typical configuration:
- Message Title
- Message
- Optional message icon and display settings
- Optional Continue button and its display name

The message page has a predefined structure. You can customize its message and certain display options, but you do not control the complete page structure.

**Example:**
- Message Title: `Registration Successful`
- Message: `Welcome {{global.variables.username}}`
- Show Continue Button: Enabled, if the user needs to continue to the next step.

The Continue button is not automatically mandatory in every use case. Enable it when the user must continue from that message node.

### B. Custom HTML Template

Custom HTML Template is used when you need complete control over the page structure, appearance and behavior.

Use it for:
- Custom login pages
- Registration forms
- OTP entry pages
- Branded user journeys
- Custom progress or information pages

It provides separate areas for HTML, CSS and JavaScript, depending on the selected content source/configuration.

#### Main fields

| Field | Purpose |
|---|---|
| HTML Template | Defines the page structure and content |
| CSS | Controls layout, colors, fonts, spacing and responsive styling |
| Script | Adds JavaScript behavior and event handling |
| Form Validation Rules | Defines validation requirements for form inputs |
| Input Schema | Defines standardized input data/variables for the template, where applicable |
| CDN URL fields | Load hosted HTML, CSS or JavaScript when using a CDN content source |

The exact fields shown can depend on the selected content source and capability configuration.

#### Important HTML restrictions

- The HTML Template field does **not** support inline event handlers such as `onclick`.
- Do **not** place `<script>` tags in the HTML Template field.
- Put JavaScript in the separate **Script** field.
- DaVinci applies an HTML allow-list/security sanitization policy. Not every HTML element or attribute is permitted.
- If using CDN-hosted assets, the CDN hostname must be included in the connector's Trusted Sites configuration.

#### Simple example

HTML Template:

```html
<div class="login-card">
  <h2>Welcome</h2>
  <p>Please enter your username.</p>

  <label for="username">Username</label>
  <input id="username" name="username" type="text" />

  <button id="continueButton" type="button">Continue</button>
</div>
```

CSS:

```css
.login-card {
  max-width: 380px;
  margin: 40px auto;
  padding: 24px;
  border-radius: 12px;
  font-family: Arial, sans-serif;
}

.login-card input {
  display: block;
  width: 100%;
  padding: 10px;
  margin: 8px 0 16px;
  box-sizing: border-box;
}

.login-card button {
  padding: 10px 18px;
  cursor: pointer;
}
```

Script:

```javascript
document
  .getElementById("continueButton")
  ?.addEventListener("click", function () {
    // Add the supported DaVinci form/flow interaction here.
  });
```

This is an illustrative HTML/CSS/JavaScript layout only. A working DaVinci form must use the supported DaVinci input/submit integration or SK-Components so that entered values are passed to the flow. A normal HTML button alone does not automatically submit data to DaVinci.

### C. SK-Components

SK-Components are prebuilt DaVinci-aware UI components that can be added to the HTML Template field.

Examples of functionality include:
- Buttons and identity-provider invocation
- Input and form-related controls
- Validation and error messages
- Polling indicators
- reCAPTCHA
- File selection or camera capture in supported scenarios

They can speed up template development and connect the UI to DaVinci behavior.

**Are SK-Components mandatory?** No. They are optional. Use them when their built-in behavior is useful. Custom HTML can also use supported SK attributes and integrations.

### Custom HTML Message vs. Custom HTML Template

| Feature | Custom HTML Message | Custom HTML Template |
|---|---|---|
| Main purpose | Simple information/confirmation page | Fully customized page |
| Page structure | Predefined | Developer-controlled within platform restrictions |
| HTML coding | Not needed for basic use | Used to define the page |
| CSS | Limited styling options | Custom CSS field |
| JavaScript | Not intended for custom page behavior | Separate Script field |
| Best for | Success, error, welcome messages | Login, registration, OTP and branded forms |

### What is mandatory for a Custom HTML Template?

There is no single rule that every optional field must be filled in. The required configuration depends on the selected content source and what the page needs to do.

- You need a valid HTML template/content source to render a custom page.
- CSS is optional if default styling is acceptable.
- JavaScript is optional unless custom client-side behavior is required.
- SK-Components are optional, but supported DaVinci-aware controls are needed when the page must collect and submit values through the flow.
- Validation rules are needed only when you want DaVinci to enforce those configured input rules.
- CDN URLs are needed only when you choose to load the relevant assets from a CDN.

**Remember:** A visual HTML page and a functioning DaVinci form are not the same thing. To pass user input to the flow, configure the supported input mapping and submit/flow interaction.

---

## 7. Integrating Flows Into Applications

After building a flow, it must be launched from an application or integration. The correct launch method depends on the application type, user experience and whether the flow needs a UI.

The supplied slide lists these five methods:

1. A PingOne flow redirect
2. An embedded DaVinci widget
3. An API call
4. A JavaScript SDK
5. The PingFederate integration

### 1. PingOne flow redirect

- The application sends the user to a PingOne authorization/flow URL.
- The browser is redirected to the identity flow.
- DaVinci runs the configured journey.
- After successful completion, the authorization process returns the appropriate result to the application, such as tokens or a SAML response depending on the protocol and configuration.

**Best for:** OIDC or SAML sign-in journeys where a full-page redirect is acceptable.

### 2. Embedded DaVinci widget

- The application embeds the DaVinci widget in its web page.
- The flow runs inside the current page rather than sending the user to a separate page.
- The application can keep the user within its own website experience.

**Best for:** Web applications that want an inline or modal authentication journey.

### 3. API call

- The application or backend starts a flow through an API request.
- Input data is sent to the flow.
- The flow performs backend processing and returns a JSON response or a flow response for the next step.
- The application is responsible for presenting any user interface.

**Best for:** Headless/backend processing, service-to-service tasks and flows that do not need DaVinci to display a page.

### 4. JavaScript SDK

- The application uses the Ping SDK for JavaScript to execute a supported flow.
- The SDK helps the application interact with the flow.
- The application has greater control over the user experience.

**Best for:** JavaScript single-page applications and supported web experiences where the application controls the UI.

### 5. PingFederate integration

- DaVinci can work with an existing PingFederate deployment.
- The PingFederate connector can invoke existing PingFederate authentication policies from a DaVinci flow.
- Depending on the configured method, the browser can be redirected to PingFederate and then returned to DaVinci, or a redirectless widget-based experience can be used.

**Best for:** Organizations that already use PingFederate and want to include its authentication capabilities in a DaVinci journey.

### Integration comparison

| Method | How it starts | Where the user experience appears | Common use |
|---|---|---|---|
| PingOne redirect | PingOne application/authorization flow | Full-page redirect | OIDC or SAML |
| DaVinci widget | Embedded widget code | Inside the host web page | Web app inline journey |
| API call | API request | Application handles UI | Headless/backend flow |
| JavaScript SDK | Ping SDK in application | Application-controlled UI | JavaScript app |
| PingFederate integration | PingFederate policy/connector | Redirect or widget, depending on setup | Existing PingFederate environment |

**Important distinction:** A standard PingOne redirect flow and an embedded DaVinci widget flow are different integration patterns. Choose the integration method before building the flow because the required trigger, UI components and execution behavior can differ.

---

## 8. Quick Revision – Interview Questions

### Q1. What is PingOne DaVinci?
PingOne DaVinci is an identity orchestration platform used to create and manage IAM journeys such as registration, login, MFA and password recovery through visual flows.

### Q2. What is orchestration?
Orchestration is the coordination of multiple steps, systems and services to complete one business or identity process.

### Q3. What is a flow?
A flow is a user journey made up of nodes connected through logical operators.

### Q4. What is a node?
A node is one task in a flow. It uses a connector and one of its capabilities.

### Q5. What is a connector?
A connector integrates DaVinci with a Ping product, third-party service or built-in function and provides capabilities that can be used as nodes.

### Q6. What is a capability?
A capability is a specific action offered by a connector, such as making an API call or displaying a custom HTML page.

### Q7. What is UI Studio?
UI Studio is used to create reusable branded HTML UI templates that can be selected in an HTTP connector's Custom HTML Template capability.

### Q8. What is the HTTP connector used for?
It can display HTML messages and custom HTML templates, make REST API calls and return custom responses.

### Q9. Difference between Custom HTML Message and Custom HTML Template?
Custom HTML Message is for a simple predefined message page. Custom HTML Template is for a page whose HTML structure, CSS and optional JavaScript behavior are customized.

### Q10. Is JavaScript mandatory in Custom HTML Template?
No. JavaScript is needed only when custom client-side behavior is required.

### Q11. Are SK-Components mandatory?
No. They are optional prebuilt components. They are useful for DaVinci-aware UI behavior such as buttons, inputs, validation and polling.

### Q12. Why do we use variables?
Variables store information that nodes can read or update. They also help pass data and make decisions in a flow.

### Q13. What are the methods to launch a DaVinci flow shown in the slide?
- PingOne flow redirect
- Embedded DaVinci widget
- API call
- JavaScript SDK
- PingFederate integration

### Q14. When should we use an API-triggered flow?
Use it for headless or backend processing where the application sends data to DaVinci and handles the user interface itself.

### Q15. What is the benefit of an embedded widget?
It allows a flow to run inside the application's existing page without a full-page redirect.

---

## 9. Important Points to Remember

- DaVinci is an orchestration platform, not just a form builder.
- A flow is made from nodes and logical operators.
- A node uses a connector and a capability.
- Connector instances hold configuration for the service/environment.
- Variables carry data and can influence branching.
- UI Studio creates reusable UI templates.
- HTTP Custom HTML Message is for simple messages.
- HTTP Custom HTML Template is for fully customized pages.
- HTML Template does not allow inline event handlers or script tags; use the separate Script field.
- CSS, JavaScript, validation rules and SK-Components are not universally mandatory.
- A normal HTML button does not automatically submit values to DaVinci; use supported DaVinci form/flow integration.
- Decide the flow integration method early: redirect, widget, API, SDK or PingFederate.

---

## 10. Official Documentation

Use the official Ping Identity documentation for current product behavior and detailed configuration:

1. [Introduction to PingOne DaVinci](https://docs.pingidentity.com/davinci/davinci_introduction.html)
2. [Flows](https://docs.pingidentity.com/davinci/flows/davinci_flows.html)
3. [Connectors](https://docs.pingidentity.com/davinci/connectors/davinci_connections.html)
4. [Core connectors](https://docs.pingidentity.com/davinci/connectors/davinci_core_connectors.html)
5. [HTTP connector – Custom HTML Message and Custom HTML Template](https://docs.pingidentity.com/connectors/http_connector.html)
6. [UI Studio](https://docs.pingidentity.com/davinci/ui_studio/davinci_ui_studio.html)
7. [Variables](https://docs.pingidentity.com/davinci/variables/davinci_variables.html)
8. [Integrating Flows into Applications](https://docs.pingidentity.com/davinci/integrating_flows_into_applications/davinci_how_to_implement_a_flow.html)
9. [Adding SK-Components](https://docs.pingidentity.com/davinci/flows/davinci_adding_sk_components.html)

*These notes combine the topics requested with the five integration methods shown in the supplied slide. Product labels and available capabilities can vary by DaVinci release and tenant configuration; use the current official documentation for exact UI steps.*
