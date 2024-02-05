Attendees:
- Sebastian Watzinger @11907556 (Security Engineer)
- Dmytro Kondrashov @01641210 (Technical Architect)

Comments and TODOs are written in *italics* under the individual points of the security guidelines.
Everything feasable should be addressed as part of the security-issue in Sprint 4.

## General Guidelines

## Cryptography

- Identify sensitive Information (Health Data, Addresses, Location Data).
- Never transmit data in plain. Use HSTS (Used by Spring Security by default).
  - *TODO: check in deployment*
- Do not store unnecessary data.
  - *done. Discussed with team in planning phase.*
- Do not cache sensitive data.
  - *We dont use caches. TODO: check if caching is deactivated in MongoDB.*
- When storing passwords:
    - Only store hashes
    - Use adaptive salted hash functions with a delay factor to mitigate risk of cracking password hashes using GPUs or rainbow tables.
    - *done. We use BCryptPasswordEncoder with work factor 10.*
- Secure setup for cryptography libraries:
    - Don't use standard/weak configuration.
    - Use secure cryptographic algorithms.
    - Use strong keys, do not reuse keys.
    - Use strong initialization vectors.
    - Don't use weak modes (for example ECB).
    - Don't use weak/broken hash functions (for example SHA1 or MD5).
    - Don't use deprecated padding methods (for example PKCS number 1 v1.5).
    - *done. Secure hash for passwords, secure hash (HMAC256) for JWT*
- Don't reveal cryptographic information through error messages.
  - *done. Frontend does not know about hash algorithm for passwords. Frontend does know the JWT hashing algorithm, but this is how JWT works.*
- Store keys and data separately.
  - *TODO*
- Never commit keys (also API-keys) to public repository.
  - *TODO discuss in MR2. Keys are stored in application.yml. Maybe out of scope for our project to store this in a secure vault / use api to get keys*


## Database & Injection

- Always sanitize all user-provided data.
  - *TODO ongoing. But since we do not use custom SQL calls, but only JPA, this should be ok.*
- If possible, use whitelists instead of blacklists.
  - *done. With endpoints: We only expose 3 endpoints publicly, the rest is behind the auth wall. TODO With user data: ongoing.*
- Never write code sanitization yourself. Use well-documented, tested libraries. Check with other team members which libraries to use / if there are already libraries included in the project.
  - *TODO ongoing: html sanitizers etc. But should generally be handled by angular. The only cases where injection is possible would be if we manually set innerHTML of elements etc.*
- For SQL:
    - Use prepared statements to prevent known injection attacks.
      - *done. Handled by JPA*
    - Use LIMIT in order to minimize the amount of data adversaries can collect in the case of a successful injection.
      - *TODO check if JPA does this automatically or if we need to configure the repositories.*
- Never store passwords in plain (see Cryptography).
  - *done. Passwords are hashed with a secure algorithm.*
- Don't expose Database port publicly.
  - *done. But still TODO check in production just to be safe.*
- Don't execute database commands as root. Use minimal access rights.
  - *TODO. Currently we use the root users.*
- Don't use standard passwords for Database. Use secure, *custom* passwords.
  - *TODO Passwords are custom, but check if secure with password guidelines.*
- Discuss with technical team: Security layer in back end through which all data passes.
  - *TODO ongoing. Check if only authorized users have access to resources in service layer in all services. Major todo*
- Before validating data, bring data to same encoding (e.g. UTF-8 etc.).
  - *should be handled by machine. TODO check if/how to configure this in spring.*



## Secure Coding

### Libraries:
- Audit libraries. Use maintained and well-tested libraries.
  - *Frontend: 2 moderate vuln (17.12.2023). Backend: 2 vulnerabilities in pom.xml according to IntelliJ. TODO check if fixable.*
- Use libraries instead of writing security-relevant code (sanitization, encryption) yourself.
  - *TODO ongoing. But mostly covered by spring securitry, JPA. HTML sanitization still ongoing.*
- Use the same libraries across the project.
  - *TODO ongoing. Check at the end of the project if we have unnecessary libraries.*

### Exception handling:
- Generally: throw early, catch late.
  - *TODO ongoing.*
- Never forward specific errors to the frontend.
    - Users should not be able to read specific logs.
    - Instead, catch error in backend and provide a custom, general error message to the user.
    - *TODO ongoing. Should be handled by Global exception handler. Check if all thrown exceptions are caught by Exception Handler.*

### Logging:
- Log files should be confidential.
  - *done. We currently do not save log files. We log only live.*
- Be careful about logging sensitive information. If files contain sensitive I., -> encrypt.
  - *TODO check if no critical information is logged*
- Log everything, but at least:
    - User Log-in (successful and failed)
    - User Log-out
    - Authorization requests
    - Data-manipulation (CRUD actions)
    - *TODO ongoing*
- Log enough information to identify malicious actors.
  - *TODO ongoing. At the moment, all endpoints log the user who accesses it.*
- Consistent logging (same framework, same format).
  - *TODO format not all the way uniform*
- Proper encoding / validation -> prevent log injection attacks (see [the OWASP article on Log Injection](https://owasp.org/www-community/attacks/Log_Injection))
  - *done. We currently do not save log files. We log only live.*

### Redirects/SSRF:
- AthleteView should not send requests to other websites (except possibly some well-defined APIs).
  - *done. We only use the mock Garmin API and Mail API. This is purely handled by the backend and does not depend on user-provided data.*
- Therefore: use whitelists for allowed domains (Don't use Blacklists/regex for this, since they can be bypassed easily).
    - Otherwise: risk of being abused as a platform for DOS/leaking sensitive data.
    - *done. Requests not dependent on user-provided data*
- Log all requests originating from the application (also to blocked domains)
  - *done.*

### Other:
- Consider using static analysis frameworks for critical code.
  - *Out of scope for the given timeframe*
- Don't expose any ports that are not needed (e.g. Database).
  - *See above. Check in Production*


## API-specific

### Authorization

- Users should only have access to objects they have permission for.
  - *TODO ongoing.*
- Example: `/activities/:id` should only be accessible if that activity belongs to the trainer/athlete currently logged in.
- Authorization checks in every endpoint that receives an id from the user.
- Don't use predictable IDs for objects.
  - *TODO discuss with team. We would nbeed to use UUID. Can be difficult to integrate in database scheme. Discuss at MR2 if this is necessary or out of scope.*
  - *18.12.2023: Team decision: Do not implement UUIDs, too time-consuming for current state of project.*
- Check if users should have access to all properties of the returned objects. (TODO check if we have objects with sensitive properties that should not be returned)
  - *TODO ongoing.*
- Check that users of one group have no access to endpoints from another group (e.g. admin endpoints) (TODO: do we have admin endpoints?)
  - *Should be done in individual methods. Doing this globally using roles could be very timeconsuming, maybe out of scope. TODO check this.*

### Authentication

- Use a dedicated log-out button.
  - *done*
- Log out user after inactivity.
  - *done. JWT timeout is implemented.*
- Never use standard/weak passwords for admin users (check password against top 10.000 password list).
  - *done. We don't have admin users at the moment.*
- Limit repeatedly failing login attempts.
    - Be careful not to create a DoS scenario for legitimate users.
    - Alert admin when brute force attacks are detected.
    - *TODO. Check out Spring DDOS protection. TODO send PR to Dmytro (Technical Architect).*
    - *18.12.2023: IPs that attack the server / repeatedly fail login should be automatically blocked by the backend (for a limited time). Check if Spring Security can handle this automatically.*
- Use strong credential recovery techniques (not Question & Answer).
    - recovery through email.
      - *done*
    - When users need to provide their email address for recovery, display the same message in the frontend no matter if the account exists or not to prevent account enumeration attacks.
      - *TODO check. Should be done.*
- Require users to again provide their passwords for sensitive flows (e.g. change email/password)
  - *TODO email cant be changed at the moment. Also check if other sensitive flows require password.*
- Implement weak password checks (see [the OWASP password complexity recommendations](https://owasp.deteact.com/cheat/cheatsheets/Authentication_Cheat_Sheet.html#password-complexity))
  - *TODO check current recommendations. Atm, minimum length is 8 characters, but no restrictions on kinds of characters.*
  - *18.12.2023: provide way to circumvent this for test users in datagen.*

### Resource Consumption

- Prevent users from allocating too many resources by limiting size of uploaded pictures (iFit files for example) and other data (e.g. comment strings, number of comments for an activity)
  - *TODO difficult to do since iFit files can get pretty large. Discuss with Stephan*
- Rate-limit the API
    - For example, prevent users from requesting thousands of account recovery emails
      - *TODO would make sense for email service.*
    - prevent users from causing the application to call other APIs too often.
      - *TODO mail service. Potentially Garmin API since in a "real" scenario we would pay for the API. Spring DDOS protection should handle this implicitely.*

### External APIs

- Do not trust data fetched from other APIs. Threat the data the same way one would treat user input.
  - *TODO ongoing. Sanitization of data from Garmin API is not yet implemented*
- Use TLS for API requests.
  - *TODO ongoing. Check in Production, since in development, the mocked API runs on localhost.*
- Sanitize data fetched from APIs.
- Don't blindly follow redirects. Use whitelist.
  - *TODO implement this when calling the Garmin API*