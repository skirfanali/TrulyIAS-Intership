# PingOne DaVinci Study Notes


# Chapter 3: Integrating PingOne SSO and Identities in DaVinci Flows

**Starting page shown in the screenshot: 293**

This chapter is about connecting DaVinci journeys with identity-related
activities and PingOne SSO. A flow can coordinate tasks such as
processing information, creating an account, and verifying that the user
controls an email address.

## Lesson 1: Setting Up Parallel Processing

**Starting page shown: 294**

### What is parallel processing?

Parallel processing means running two or more independent tasks at the
same time instead of waiting for one task to finish before starting the
next.

**Example:** During registration, a flow might: - check whether the
submitted email address is already registered; and - validate other
submitted profile information.

If these tasks do not depend on each other's results, they may be run in
parallel. The flow then waits for the required results before moving
forward.

### Parallel vs. sequential processing

  -----------------------------------------------------------------------
  Sequential processing               Parallel processing
  ----------------------------------- -----------------------------------
  Task B starts after Task A          Independent tasks can run at the
  finishes.                           same time.

  Useful when one task needs the      Useful when tasks do not depend on
  previous task's output.             one another.

  Can take longer when tasks are      Can reduce total waiting time.
  independent.                        
  -----------------------------------------------------------------------

### Typical flow pattern

1.  Receive the user's input.
2.  Start the independent tasks.
3.  Wait for the required task results.
4.  Check whether each task succeeded.
5.  Continue to the next step or handle an error.

### Important considerations

-   **Dependencies:** Do not run a task in parallel if it requires the
    output of another task.
-   **Error handling:** Decide what happens if one branch fails or times
    out.
-   **Data mapping:** Make sure each branch receives the values it
    needs.
-   **Completion:** Confirm that the flow waits for all required results
    before continuing.
-   **Side effects:** Avoid accidentally creating duplicate accounts or
    sending duplicate notifications.

### Example

A registration flow needs to check an email and validate a phone number.
If both checks are independent, they can run in parallel. The flow
proceeds only after it has the results it needs.

### Quick revision

**Q. Why use parallel processing?**\
To execute independent tasks at the same time and potentially reduce the
total time taken by a flow.

**Q. When should sequential processing be used?**\
When a later task depends on the result of an earlier task.

------------------------------------------------------------------------

## Lesson 2: Automating Flows With DaVinci Admin APIs

**Starting page shown: 305**

### What are Admin APIs?

Admin APIs are programmatic interfaces used to manage or automate
administrative operations. Instead of manually repeating supported
management tasks in the user interface, an authorized system can call an
API.

Depending on the available API and permissions, administrative
automation may include tasks such as managing flow-related resources or
retrieving configuration information. The exact supported operations
must be checked in the API documentation for the tenant and product
version.

### Why use API automation?

-   Reduce repetitive manual work.
-   Make repeatable administrative tasks easier.
-   Integrate administration into deployment or operational scripts.
-   Support consistent processes across environments.
-   Reduce avoidable configuration mistakes.

### General API request lifecycle

1.  **Identify the operation:** Find the API endpoint and HTTP method in
    the official API documentation.
2.  **Authenticate:** Obtain the required authorization using the
    supported method.
3.  **Prepare the request:** Add the required headers, parameters, and
    request body.
4.  **Send the request:** Call the endpoint.
5.  **Inspect the response:** Check the HTTP status and response body.
6.  **Handle errors:** Log useful details safely and decide whether a
    retry is appropriate.
7.  **Verify the result:** Confirm that the intended administrative
    change occurred.

### Common HTTP methods

  Method   General purpose
  -------- ------------------------------------------
  GET      Retrieve information
  POST     Create a resource or submit an operation
  PUT      Replace or update a resource
  PATCH    Partially update a resource
  DELETE   Delete a resource

These are general HTTP conventions. Always follow the method specified
by the particular DaVinci API endpoint.

### Security best practices

-   Use only the permissions required for the task.
-   Protect API credentials and tokens.
-   Never place secrets in frontend code or public repositories.
-   Use secure transport (HTTPS).
-   Do not log access tokens, passwords, or other secrets.
-   Handle expired tokens and authorization failures safely.
-   Test administrative automation in a non-production environment
    first.

### Example scenario

An administrator wants to automate a supported flow-management task. A
script authenticates to the relevant API, sends the documented request,
checks the response, and records whether the operation succeeded.

### Quick revision

**Q. What is the purpose of an Admin API?**\
It allows supported administrative operations to be performed
programmatically.

**Q. Why is API authentication important?**\
It ensures that only an authorized caller can perform protected
operations.

------------------------------------------------------------------------

## Lesson 3: Creating Registered Accounts

**Starting page shown: 306**

### What is account registration?

Account registration is the process of collecting a new user's
information and creating an identity account so that the user can access
an application or service.

A registration journey commonly collects information such as: - name; -
email address; - username, if required; - password or another enrollment
method; and - any additional profile information required by the
application.

Only collect information that is needed for the service.

### Typical registration flow

1.  Display the registration form.
2.  Collect the user's information.
3.  Validate required fields and input formats.
4.  Check whether the account identifier (for example, email or
    username) is already in use.
5.  Apply the required password or authentication policy, if a password
    is being enrolled.
6.  Create the identity account using the configured identity
    integration.
7.  Provide the next step, such as email verification.
8.  Display a clear success or failure message.

### Validation examples

  Field      Example validation
  ---------- ------------------------------------------
  Name       Required; reject blank input
  Email      Required; validate email format
  Username   Check format and uniqueness
  Password   Apply the configured password policy
  Consent    Record required consent where applicable

### Important registration outcomes

-   **Success:** The account was created.
-   **Duplicate account:** The identifier is already associated with an
    account.
-   **Validation failure:** One or more submitted fields are invalid.
-   **Integration failure:** The identity service could not complete the
    operation.
-   **Unknown outcome:** The request may have timed out; avoid blindly
    repeating account creation without checking whether the account
    already exists.

### Security considerations

-   Never store or expose plaintext passwords in flow logs.
-   Use the identity platform's supported account-creation and
    password-handling mechanisms.
-   Avoid revealing whether a particular email address is registered
    when that could enable account enumeration.
-   Apply rate limits and abuse protections to public registration.
-   Validate data on the trusted server or identity service, not only in
    the browser.

### Example scenario

A new user submits a registration form. The flow validates the input,
checks for an existing account, creates the account through the
configured identity integration, and then directs the user to verify
their email address.

### Quick revision

**Q. What is account registration?**\
It is the process of collecting user details and creating a new identity
account.

**Q. Why check for an existing account?**\
To avoid duplicate accounts and provide the correct next step to the
user.

------------------------------------------------------------------------

## Lesson 4: Verifying an Email Address

**Starting page shown: 342**

### What is email verification?

Email verification is a process used to confirm that a user can access
the email inbox they supplied during registration or an account update.

It helps establish control of the email address. It does not, by itself,
prove a person's real-world identity.

### Typical email-verification flow

1.  The user submits an email address.
2.  The system creates a verification challenge.
3.  The system sends a verification message containing a link or code.
4.  The user opens the link or enters the code.
5.  The system checks that the challenge is valid.
6.  The system marks the email address as verified.
7.  The flow displays the result and continues.

### Verification link or code requirements

A secure verification mechanism should generally: - use a sufficiently
unpredictable token or code; - expire after a limited period; - be
usable only for the intended account and purpose; - prevent reuse after
successful verification; - avoid exposing sensitive account
information; - use HTTPS for verification links; and - apply appropriate
attempt limits.

### Resend verification

A resend option is useful when the user did not receive the message or
the link expired.

A good resend design should: 1. Confirm that the request is eligible. 2.
Apply a cooldown or rate limit. 3. Generate a fresh verification
challenge when appropriate. 4. Send the message. 5. Show a neutral
confirmation message.

Rate limiting helps prevent email abuse and excessive message sending.
Avoid revealing whether an email address belongs to an account.

### Common problems

  -----------------------------------------------------------------------
  Problem                             Possible cause or response
  ----------------------------------- -----------------------------------
  Email not received                  Check spam folder, address, and
                                      mail delivery configuration

  Link expired                        Request a new verification link

  Link already used                   Show that verification is complete
                                      or provide a safe next step

  Invalid token                       Reject it and offer a new
                                      verification request

  Too many requests                   Ask the user to wait before trying
                                      again
  -----------------------------------------------------------------------

### Quick revision

**Q. What does email verification confirm?**\
It provides evidence that the user can access the submitted email inbox.

**Q. Why should a verification token expire?**\
To limit the period in which a stolen or exposed token can be used.

------------------------------------------------------------------------

# Chapter 4: Building an Authentication Flow in DaVinci

**Starting page shown in the screenshot: 369**

This chapter focuses on building an authentication journey.
Authentication checks whether a user is the person they claim to be. A
DaVinci flow can coordinate the screens, decisions, identity
integrations, and outcomes involved in that journey.

## Lesson 1: Handling Authentication

**Starting page shown: 370**

### What is authentication?

Authentication is the process of verifying a user's identity before
allowing access to a protected application or service.

It is different from authorization: - **Authentication:** Who are you? -
**Authorization:** What are you allowed to access?

### Typical authentication flow

1.  The user opens the application and selects Login.
2.  The application starts the authentication journey.
3.  The user provides an identifier, such as a username or email.
4.  The flow invokes the configured authentication method or identity
    service.
5.  The credentials or authentication response are validated.
6.  The flow handles success or failure.
7.  On success, the user is returned to the application through the
    configured sign-in process.

### Authentication outcomes

-   **Success:** Continue to the application or the next required
    security step.
-   **Invalid credentials:** Show a safe error and allow another
    attempt.
-   **Locked or disabled account:** Follow the account policy and
    provide an appropriate message.
-   **Service error:** Handle the failure without exposing internal
    details.
-   **Additional verification required:** Continue to another
    authentication step if policy requires it.

### Important security practices

-   Use HTTPS.
-   Do not display passwords in logs or error messages.
-   Apply suitable rate limits and account-protection policies.
-   Avoid detailed errors that reveal whether a username exists.
-   Use the identity platform's supported session and token handling.
-   Do not treat a successful screen display as proof of authentication;
    rely on the trusted authentication result.

### Example

A user enters an email and password. The flow sends the information
through the configured authentication integration. If validation
succeeds, the journey continues; otherwise, it shows a safe failure
message.

### Quick revision

**Q. What is the main purpose of an authentication flow?**\
To coordinate the steps required to verify a user's identity.

**Q. What is the difference between authentication and authorization?**\
Authentication verifies identity; authorization determines permissions.

------------------------------------------------------------------------

## Lesson 2: Handling Forgotten Passwords

**Starting page shown: 411**

### What is a forgot-password flow?

A forgot-password flow allows a user who cannot remember their password
to regain access by completing a secure recovery process.

Password recovery is sensitive because an attacker may try to take over
another person's account.

### Typical password-reset journey

1.  The user selects **Forgot Password**.
2.  The user submits the account identifier, such as an email address.
3.  The system responds with a neutral message that does not reveal
    whether the account exists.
4.  If the account is eligible, the system sends a recovery link or code
    through the configured channel.
5.  The user opens the link or enters the code.
6.  The system validates the recovery challenge.
7.  The user chooses a new password.
8.  The system enforces the configured password policy.
9.  The password is updated using the supported identity-service
    operation.
10. The user receives confirmation and follows the configured sign-in or
    session policy.

### Password-reset security

-   Use unpredictable, purpose-specific recovery tokens.
-   Expire recovery links or codes.
-   Invalidate a token after successful use.
-   Apply rate limits to reset requests and code attempts.
-   Do not send the existing password to the user.
-   Do not reveal whether an account exists.
-   Do not log passwords or recovery secrets.
-   Consider invalidating existing sessions after a password change,
    according to the application's security policy.

### Common errors

  -----------------------------------------------------------------------
  Situation                           Safe handling
  ----------------------------------- -----------------------------------
  Invalid or expired reset link       Ask the user to request a new link

  Password does not meet policy       Explain the password requirements
                                      without exposing secrets

  Too many attempts                   Temporarily limit further attempts

  Email delivery failure              Show a safe message and provide an
                                      appropriate retry path

  Update operation fails              Do not claim the password changed;
                                      allow a safe recovery attempt
  -----------------------------------------------------------------------

### Example

A user forgets their password and requests a reset. The flow sends a
time-limited recovery link. After the user proves control of the
recovery channel, they set a new password that meets the configured
policy.

### Quick revision

**Q. Why should a forgot-password response be neutral?**\
To reduce account enumeration, where an attacker discovers which email
addresses have accounts.

**Q. Why should reset links expire?**\
To reduce the risk of old or exposed recovery links being used later.

------------------------------------------------------------------------

## Lesson 3: Adding an Authentication Method

**Starting page shown: 438**

### What is an authentication method?

An authentication method is a way for a user to prove their identity. A
flow may support one or more methods depending on application
requirements and security policy.

Examples include: - password; - one-time passcode (OTP); -
authenticator-app code (TOTP); - passkey or other supported passwordless
method; - external identity provider sign-in; and - a second factor used
in multi-factor authentication.

The available methods depend on the identity services, connectors, and
configuration enabled in the environment.

### Why add another method?

-   Give users an alternative sign-in option.
-   Support stronger authentication.
-   Provide a recovery or fallback method.
-   Support different user groups or application requirements.
-   Reduce reliance on a single credential type.

### General flow design

1.  Decide which authentication method is required.
2.  Identify the identity service or connector that supports it.
3.  Collect only the input needed for that method.
4.  Invoke the relevant verification operation.
5.  Check the result returned by the trusted service.
6.  Continue on success.
7.  Handle failure, cancellation, timeout, and retry cases.
8.  Ensure the method is enrolled or available only under the intended
    account and policy.

### Example: Adding an OTP step

1.  The user completes the initial sign-in step.
2.  The flow starts the OTP challenge through the configured service.
3.  The user receives a one-time code through the enrolled channel.
4.  The user enters the code.
5.  The service validates the code.
6.  The flow continues only if the verification succeeds.

An OTP should have a limited validity period and attempt limits. A code
should not be accepted repeatedly unless the method explicitly supports
that behavior.

### Multi-factor authentication (MFA)

MFA uses more than one type of evidence to verify a user. Common factor
categories are: - **Something you know:** password or PIN. - **Something
you have:** registered device, security key, or authenticator. -
**Something you are:** biometric characteristic.

Two passwords are not two different factor types. A password plus a
verified authenticator factor can provide two different categories.

### Quick revision

**Q. What is MFA?**\
MFA verifies a user using two or more different categories of
authentication factors.

**Q. Why add another authentication method?**\
To provide alternative or stronger ways to verify users, according to
the application's requirements.

------------------------------------------------------------------------

# End-to-End Practice: Registration, Verification, and Login

Use this as a conceptual lab that connects the topics from both
chapters. The exact nodes and connector settings depend on the
integrations available in your DaVinci environment.

## Part A: Registration

1.  Create a registration entry point.
2.  Collect name, email, and the required enrollment information.
3.  Validate the submitted data.
4.  Check for an existing account.
5.  Create the account through the configured identity integration.
6.  Start email verification.
7.  Show a clear result to the user.

## Part B: Email verification

1.  Send a verification link or code.
2.  Provide a way to submit the verification challenge.
3.  Validate the challenge with the trusted service.
4.  Mark the email as verified only after successful validation.
5.  Add safe handling for expired and invalid challenges.
6.  Add a resend option with cooldown and rate limiting.

## Part C: Login

1.  Display the login entry point.
2.  Collect the required identifier and credential.
3.  Invoke the configured authentication integration.
4.  Check the trusted result.
5.  Continue on success.
6.  Show a safe failure message on failure.
7.  Add another authentication method if required by policy.

## Part D: Forgot password

1.  Add a **Forgot Password** option.
2.  Collect the account identifier.
3.  Return a neutral response.
4.  Send a time-limited recovery link or code through the configured
    service.
5.  Validate the recovery challenge.
6.  Collect and validate the new password.
7.  Update the password through the identity integration.
8.  Confirm success only after the update succeeds.

------------------------------------------------------------------------

# Important Terms

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  DaVinci Flow                        A visual workflow that coordinates
                                      steps, decisions, and integrations

  Connector                           An integration component that lets
                                      a flow communicate with an external
                                      service

  Identity                            Information representing a user or
                                      account

  SSO                                 Single Sign-On; lets a user access
                                      connected applications through an
                                      identity-provider sign-in

  Authentication                      Verifying who a user is

  Authorization                       Deciding what an authenticated user
                                      can access

  Parallel processing                 Running independent tasks at the
                                      same time

  Admin API                           An API for supported administrative
                                      operations

  Registration                        Creating a new user account

  Email verification                  Confirming control of an email
                                      inbox

  OTP                                 One-time passcode

  TOTP                                Time-based one-time password

  MFA                                 Multi-factor authentication

  Password recovery                   A process for securely resetting a
                                      forgotten password

  Rate limiting                       Restricting how frequently an
                                      operation can be requested

  Token expiry                        The time after which a token is no
                                      longer valid
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# Interview and Revision Questions

1.  What is PingOne DaVinci, and what role does it play in an identity
    journey?
2.  What is the difference between sequential and parallel processing?
3.  When is parallel processing unsuitable?
4.  What is an Admin API, and why would an administrator automate a
    task?
5.  What are the main stages of user registration?
6.  Why should a registration flow check for an existing account?
7.  What does email verification prove, and what does it not prove?
8.  Why should verification links and codes expire?
9.  What is the difference between authentication and authorization?
10. What are the main stages of a login flow?
11. Why should a forgot-password flow avoid revealing whether an account
    exists?
12. What protections should be applied to password-reset requests?
13. What is an authentication method? Give three examples.
14. What is the difference between OTP and TOTP?
15. What is MFA, and why should its factors come from different
    categories?
16. Why should passwords and tokens never be written to flow logs?
17. How should a flow handle a connector timeout?
18. Why should a flow verify the result from the identity service before
    showing success?

------------------------------------------------------------------------

# Practical Checklist

-   [ ] I can explain parallel and sequential processing.
-   [ ] I can identify tasks that can safely run in parallel.
-   [ ] I understand the general purpose of DaVinci Admin APIs.
-   [ ] I can describe the stages of account registration.
-   [ ] I can explain email verification and resend protection.
-   [ ] I can describe a basic authentication journey.
-   [ ] I can explain a secure forgot-password journey.
-   [ ] I can explain how an additional authentication method fits into
    a flow.
-   [ ] I understand the difference between authentication and
    authorization.
-   [ ] I know why rate limiting, token expiry, and safe error messages
    matter.

------------------------------------------------------------------------

## Source and accuracy note

The screenshots establish the chapter titles, lesson titles, and
starting page numbers only. They do not expose the book's detailed
procedures, screenshots, API endpoints, or exact DaVinci configuration.
For an exact page-by-page summary, provide the relevant chapter pages or
PDF. Use the official Ping documentation for the precise API endpoints,
connector names, and current configuration fields in your tenant.
