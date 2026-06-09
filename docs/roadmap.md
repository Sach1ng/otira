# Roadmap

> Phases and a 30/60/90 view. Keep it honest and current; this is "what's next" at a glance.

## Phases
1. **Validate & line up clients** *(now)* — learn the model, sharpen the pitch, secure 1–2
   lighthouse wine **design partners** (Cameron's lead + his own business), find the engineer.
2. **First deployment** — ship the email→order/intake coworker on a real client's data; capture
   quantified outcomes; parallel-run.
3. **Harden the product** *(~couple months with design partners)* — get the product into a good
   enough state to sell beyond the first cohort; validate reusability.
4. **Go to market quietly + scale the team** — stand up **sales reps** quietly working other wine
   companies (move before word gets out and competitors copy), recruit a **CTO**, and pitch
   **accelerators** for funding to pay engineers + sales reps.
5. **Expand within the client + network** — add use cases (invoice→QBO, replenishment→PO,
   reporting); use the wine network for referrals (land-and-expand).
6. **Productize the engine** — harden the reusable connector library + context method; broaden verticals.

## This week (sprint)
Goal: lock the people + foundations so we can start building for real.
- [ ] **Wine contact visits this weekend** — use it to kick off design-partner conversations and
  hit the ground running.
- [ ] **Hire the engineer** — bring on a **full-time graduate engineer (India)** to own
  architecture and scope exactly what needs building this week (see [`decisions.md`](decisions.md) D10).
- [ ] **Define the build** — with the engineer, draft the initial architecture + the concrete
  task list for the first deployment.
- [ ] **Draft the design-partner proposal** — discounted, deferred-billing offer (see
  [`offerings.md`](offerings.md) "Design partner program").
- [ ] **Talk to friends** for input/intros: **Shubham, Weber, Ravi**.
- [ ] **Line up advisors** — preferably people in the **connector/integration space**
  (SAP, Salesforce, Sage, Traverse) for architecture + go-to-market insight.

## By end of June (milestone)
- [ ] **1–2 design partners signed** — agreement + proposal in place (discounted, charge only once
  the product is working). This is the gate to start building in earnest.

## 30 / 60 / 90 (working)

### Next 30 days
- [ ] Finalize the **plain-English one-pager** ([`one-pager.md`](one-pager.md)).
- [ ] Align the three founders on roles + Cameron's role.
- [ ] Run discovery with Cameron + 1–2 more warm leads (Davis chat to learn).
- [ ] Identify/court an **AI engineer** (hire / cofounder / fractional).
- [ ] Pick a working **company name**.

### 60 days
- [ ] Sign first lighthouse client on a fixed-scope discovery sprint.
- [ ] Build connectors v0 (email ingestion, QBO) + context layer for client #1.
- [ ] Ship a working **email→order/intake** prototype on real data.

### 90 days
- [ ] Harden + parallel-run the first automation; capture ROI metrics.
- [ ] Add a second use case; line up client #2 via referral.
- [ ] Begin **CTO** search.
- [ ] Stand up **sales reps** quietly courting other wine companies (before word spreads).
- [ ] Pitch **accelerators** for funding (to pay engineers + sales reps); decide raise vs. bootstrap.

## Dependencies / risks
- **Engineer** gates anything that moves money (see [`decisions.md`](decisions.md) D7).
- **Data access** (APIs vs. CSV-only) per client affects scope.
- **Reusability** assumptions affect margins — validate during client #1.

> Update this whenever priorities shift; mirror big changes into `decisions.md`.
