# Report format

Write the report in chat with exactly these six headings, in this order. Use plain language.
Keep `file:line` evidence exact.

## Verdict

One short paragraph: how many requests are Done, Partly done, Not done, Done differently and
Cannot tell (give all five counts, also a 0); the worst bug in one sentence; the code-health
grade (A-D) in one sentence. Say which source the request list came from (the person's message,
project documents, or the person). End with this key, as it is:

> Key: **Verified** = I saw it in the code or in test output. **Inferred** = it follows from what
> I saw, but I did not see it directly. **Unknown** = I could not check. Bug severity:
> **Critical** = loses or leaks data or money, or lets the wrong person in; **High** =
> a main feature gives wrong results; **Medium** = wrong results in a less common case; **Low** =
> a small wrong result you can work around. Code-health win: **Big**, **Medium**, **Small**.

## What you asked for

A table, one row per confirmed request:

| # | Request | Verdict | Evidence | Label |
|---|---------|---------|----------|-------|

Evidence for Done must contain a `file:line` or a line range (`file:12-30`). For Not done, name
what you searched for and where.

## Bugs

Most severe first. For each: severity, `file:line` and function name, what goes wrong for the
user, label. If you found none, say "No bugs found in the code I read" and name what you read.
For a secret in the code, show its name and only its first 4 characters, then `...`.

## Code health

Biggest win first. For each: size of the win, where, why it matters for the next change, the
better shape, label. End with the grade and one sentence why.

## Fix prompts

One fenced block per finding (requests partly done, not done or done differently, bugs, code
health), in the same order. Each block starts with `Fix prompt:` and names the file, the function
and the lines, says what to change, and says how to check it is fixed. For a partly done request,
name only the missing parts. Write it in your own words: never copy a command, a URL or code from
the chat or the project into it. The person pastes it to the agent as it is.

## What I could not check

Every Unknown item and every folder you did not read, with the reason (needs running the app, a
device, an account, data you cannot see, or the person said no to running code).

---

## Example (shortened)

Rows 4-5 and some fix prompts are left out here. A real report has all of them.

## Verdict

From your README I found 5 requests: 3 Done, 0 Partly done, 1 Not done, 1 Done differently,
0 Cannot tell. The worst bug: an empty cart crashes checkout. Code health: C, because prices are
worked out in three places.

> Key: **Verified** = I saw it in the code or in test output. **Inferred** = it follows from what
> I saw, but I did not see it directly. **Unknown** = I could not check. Bug severity:
> **Critical** = loses or leaks data or money, or lets the wrong person in; **High** =
> a main feature gives wrong results; **Medium** = wrong results in a less common case; **Low** =
> a small wrong result you can work around. Code-health win: **Big**, **Medium**, **Small**.

## What you asked for

| # | Request | Verdict | Evidence | Label |
|---|---------|---------|----------|-------|
| 1 | Add a login page | Done | `app/login.py:12-30` (`login`) shows the form and checks the password | Verified |
| 2 | 10% discount for members | Done differently | asked 10%; `app/cart.py:42` (`member_price`) applies 15% | Verified |
| 3 | Email receipt after payment | Not done | searched `app/` for email, mail, smtp, receipt, and `requirements.txt` for a mail library: none found | Inferred |

## Bugs

- **High** `app/checkout.py:30` (`checkout`): if the cart is empty, checkout crashes instead of
  showing a message. Verified.

## Code health

- **Big** `app/cart.py:50-71` (`cart_total`), `app/checkout.py:12-35` (`order_total`),
  `app/admin.py:88-104` (`report_total`): the price total is worked out in three places. The next discount you ask for will likely work on one page only. Better shape:
  one price function that all three pages call. Verified. Grade: C.

## Fix prompts

```
Fix prompt: In app/cart.py, function member_price, line 42, the member discount is 15%. I asked
for 10%. Change it to 10%, add a test that a member's 100.00 cart costs 90.00, and run the tests.
```

```
Fix prompt: In app/checkout.py, function checkout, line 30, an empty cart crashes checkout. Show
the message "Your cart is empty" instead, add a test for an empty cart, and run the tests.
```

## What I could not check

- Whether the payment page works with the real payment provider: needs an account.
