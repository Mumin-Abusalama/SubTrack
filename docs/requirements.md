# SubTrack – Requirements (MVP)

## 1. Overview
SubTrack helps individuals track recurring subscriptions, see what they spend
each month and year, and avoid paying for things they no longer use.

MVP goal: a working personal subscription tracker. Business features come later.

## 2. Users
- **Individual user**: tracks their own personal subscriptions.
  (Business admins and employees are out of scope for the MVP.)

  ## 3. User stories

### US-01 Register
As a new user, I want to create an account so that my subscriptions are saved privately.
- Email must be unique; registering with an existing email shows an error.
- Password must be at least 12 characters.
- Passwords are stored hashed, never in plain text.

### US-02 Log in and out
As a user, I want to log in and out so that only I can access my data.
- Wrong email or password shows the same generic error (no hint which was wrong).
- After logging out, protected pages and API endpoints are no longer accessible.

### US-03 Add a subscription
As a user, I want to add a subscription so that I can track what I pay for.
- Required: name, cost, billing cycle (monthly/yearly), next renewal date.
- Optional: category, notes, trial end date.
- Cost must be greater than 0.

### US-04 View my subscriptions
As a user, I want to see a list of my subscriptions so that I know what I'm paying for.
- I only ever see my own subscriptions.
- The list is sorted by next renewal date (soonest first).

### US-05 Edit a subscription
As a user, I want to edit a subscription so that I can keep its details accurate.
- All fields from US-03 can be changed, with the same validation.
- I cannot edit another user's subscription (the API returns 404).

### US-06 Delete a subscription
As a user, I want to delete a subscription I added by mistake.
- I am asked to confirm before deleting.
- I cannot delete another user's subscription (the API returns 404).

### US-07 Mark a subscription as cancelled
As a user, I want to mark a subscription as cancelled so that I can see what I've cut.
- Status changes to "cancelled" and the cancellation date is recorded.
- Cancelled subscriptions are excluded from spending totals but stay in my history.

### US-08 Track free trials
As a user, I want to record free trials so that I cancel them before I'm charged.
- A subscription with status "trial" must have a trial end date.
- Trials ending within 7 days are highlighted.

### US-09 See monthly and annual spend
As a user, I want to see my total monthly and annual spend so that I understand my costs.
- Yearly subscriptions count as cost ÷ 12 towards the monthly total.
- Monthly subscriptions count as cost × 12 towards the annual total.
- Cancelled subscriptions are excluded.

### US-10 Upcoming renewals
As a user, I want to see which subscriptions renew soon so that I can decide whether to keep or cancel them before I'm charged.
- Shows active subscriptions with a next renewal date within the next 30 days.
- Shows trials whose trial end date is within the next 30 days, labelled "Trial ends".
- Cancelled subscriptions never appear.
- Sorted soonest first; each item shows name, cost, date and days remaining.

### US-11 Dashboard
As a user, I want a dashboard summarising my subscriptions so that I can understand my spending at a glance.
- Shows key statistics: monthly spend, annual spend, number of active subscriptions, and number of active trials.
- Shows the next 5 upcoming renewals (using the rules from US-10), with a link to the full list.
- Shows spending by category as a chart.
- A new user with no subscriptions sees a friendly message and an "Add your first subscription" button instead of empty charts.

## 4. Out of scope for the MVP
- Email reminders (Phase 10)
- Spending budgets and savings recommendations
- Business workspaces, licences, roles, audit logs
- Currency conversion
- Connecting to bank accounts or importing transactions

## 5. Data entities

### User
- id
- email (unique)
- password_hash
- created_at

### Subscription
- id
- user_id (owner – links to User)
- name
- cost (decimal, never float)
- currency (e.g. EUR)
- billing_cycle (monthly | yearly)
- next_renewal_date
- category (fixed list)
- status (active | trial | cancelled)
- trial_end_date (only for trials)
- cancelled_at (only for cancelled)
- notes
- created_at, updated_at

### Categories (fixed list for MVP)
Streaming, Music, Software, Cloud Storage, Gaming, Fitness, News, Education, Other

## 6. Business rules
- Monthly equivalent = cost (monthly) or cost ÷ 12 (yearly).
- Annual equivalent = cost × 12 (monthly) or cost (yearly).
- Totals include "active" subscriptions only; trials and cancelled are excluded.
- Money is stored exactly; rounding to 2 decimal places happens only for display.
- For the MVP, totals assume all subscriptions use the same currency.

## 7. Edge cases
1. **Renewal date in the past**: if today is after next_renewal_date, the date should
   roll forward by one billing cycle (or be flagged as overdue).
2. **Month-end renewals**: a monthly subscription renewing on 31 January – what is the
   next date in February?
3. **Rounding**: €100/year ÷ 12 = €8.333… Summing rounded values gives a different
   total than rounding the sum.
4. **Expired trial**: the trial end date passes and the user hasn't updated the status.
5. **Mixed currencies**: a user adds subscriptions in EUR and USD.

## 8. Non-functional requirements
- Every API endpoint checks that the user owns the data it accesses.
- All input is validated at the API boundary.
- No secrets are committed to Git; configuration lives in .env files.
- New features include automated tests.
- The whole stack runs locally for free with Docker Compose.

## 9. Open questions
- Should the renewal date roll forward automatically, or should the user confirm it?
- Should trials count towards spending once they convert to paid?