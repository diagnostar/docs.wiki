Subscriptions are meant for providers alone. A provider can only access the portal when their subscription is still valid. All providers would have a trial period of 60 days. When the trial period expires, they will be forced to subscribe to a plan

Process Flow:
- the provider is redirected to the plan page on expiry
- the provider selects a subscription plan of their choice
- the provider enter/updates their billing information
- the provider sees the checkout page showing their name, subscription plan, amount and "Subscribe" button
- When the "Subscribe" button is clicked, the provider is redirected to Stripe checkout to complete payment

DB modifications
- add `trial_expires_at` to `users` table; This trial expiry date will be set on the date the provider was created
- create Plan Model that will store different prices

subscription_plans table
- id
- name
- amount
- stripe_price_id
- timestamp
- softDeletes()