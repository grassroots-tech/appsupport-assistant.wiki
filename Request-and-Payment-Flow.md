# Request and Payment Flow

## How a page request works

```mermaid
sequenceDiagram
    participant B as Browser
    participant I as ingress-nginx
    participant R as Rails pod
    participant D as PostgreSQL
    participant C as Redis
    B->>I: HTTPS GET /storefronts/42
    I->>R: Forward to gtm-app-web
    R->>C: Check cache / session
    R->>D: Load storefront and products
    D-->>R: Rows
    R-->>I: HTML page
    I-->>B: 200 OK
```

If any step fails, the user sees an error. Where it fails tells you what to check:

| User sees | Most likely layer | First check |
|---|---|---|
| Site can't be reached | DNS, ingress, or cluster stopped | Is AKS running? `kubectl get nodes` |
| Security / certificate warning | cert-manager | `kubectl get certificate -n gtm` |
| 502 / 503 Bad Gateway | Rails pods not ready | `kubectl get pods -n gtm` |
| 500 Internal Server Error | Rails code or config | Rollbar, then `kubectl logs` |
| Very slow pages | Database or Redis | Is PostgreSQL running? |

## How a purchase works (Buyer Fee)

```mermaid
sequenceDiagram
    participant B as Buyer
    participant R as Rails app
    participant S as Stripe
    participant N as Nonprofit fund
    B->>R: Checkout (cart total)
    R->>R: Add Buyer Fee ($2-4) if buyer is outside the community
    R->>S: Create charge (total + fee)
    S-->>R: Payment succeeded / failed
    R->>R: Save order, record fee
    R-->>B: Receipt page + email (SendGrid)
    R->>N: Fee is credited to the community's project fund
```

### Rules support must know

- The **Buyer Fee applies only to outside buyers**. Community members don't pay it.
- Fees fund community projects that members **vote** on. The fee is not the platform's revenue.
- Money amounts are stored as exact decimals, never floating-point numbers.
- **Never re-run a charge by hand.** If Stripe says the charge failed, the order was not paid. Check the Stripe dashboard before telling a buyer anything.

## How a photo upload works

1. The user picks an image in a storefront or project form.
2. The request passes through ingress-nginx, which **rejects anything over 25 MB** with `413 Request Entity Too Large`.
3. Rails saves the file to the Azure Files volume mounted in the pod.
4. The file survives pod restarts because the volume is persistent.

## How sign-up works

1. The user fills in the form; **reCAPTCHA** checks they are human.
2. Rails creates the account and sends a confirmation email through **SendGrid**.
3. The user clicks the link to confirm. Unconfirmed users can't log in.
