# Login form validation and error handling

Status: draft · Owner: project maintainer

## Goal

Help users correct missing or invalid login details and understand unsuccessful
sign-in attempts in the existing App.vue login form. Keep the Romanian UI,
password visibility button, and existing simulated authentication.

## Out of scope

- An API, network error handling, a database, or persistent authentication.
- New dependencies, registration, password recovery, or account lockout.
- Changing the existing simulated account or enforcing password strength rules.
- Changes to the authenticated clock view or the page's overall design.

## Behavior

- [ ] Given the login page is opened, both fields are empty, the password is
      hidden, and no validation or authentication error is displayed.
- [ ] Given both fields are empty, when I submit the form, I see
      "Introdu adresa de e-mail." and "Introdu parola." beside their fields,
      remain on the login page, and focus moves to the email field.
- [ ] Given an incorrectly formatted email address, when I submit the form,
      I see "Introdu o adresă de e-mail validă." and focus moves to the email
      field. Surrounding whitespace is ignored when checking the email.
- [ ] Given a valid email address and an empty password, when I submit the form,
      I see "Introdu parola." and focus moves to the password field.
- [ ] Given a validation error, the affected input is marked invalid and is
      associated with its visible error message for assistive technology.
- [ ] Given a field has a validation error, when I correct that field, its
      error clears without needing another submission.
- [ ] Given a valid email format and a nonempty password that do not match the
      simulated account, when I submit the form, I see
      "E-mail sau parolă incorecte." as an announced form error, remain on the
      login page, and retain the entered values.
- [ ] Given an authentication error, when I edit either field, that form error
      clears so it no longer describes an earlier attempt.
- [ ] Given either login input has focus, pressing Enter performs the same
      validation and authentication as clicking "Intră".
- [ ] Given the existing simulated account details, when I submit the form,
      authentication succeeds and the existing authenticated view appears.
      The password is compared exactly, including whitespace.
- [ ] Given the login form, when I activate the eye button with the mouse or
      keyboard, it toggles password visibility without changing the entered
      password, submitting the form, or clearing error messages.
- [ ] Given I have signed in, when I choose "Iesire", the login form reappears
      with no stale errors and with the password hidden.

## Done when

- [ ] Every behavior line has been checked.
- [ ] bin/check is green, including the Docker production build.
- [ ] Browser verification results and any unavailable checks are reported.
