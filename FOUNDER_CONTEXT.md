# Founder Context — HealthPoint.lk

This file gives the Founder Skills in `.claude/skills/` the business context for HealthPoint.lk.

> **Scope rule:** This project is only for **HealthPoint.lk**. Do not use, reference or mix in information, founder context, strategies or instructions from any other business or project.
>
> **Accuracy rules:**
> - Treat only the **Confirmed** sections as facts.
> - Never present **Planned**, **Assumption** or **Missing** items as facts in any output.
> - **Nothing in the product architecture is confirmed as implemented.** Describe it as planned (for example "HealthPoint.lk is being designed to…"), never as available today, until the founder verifies it.
> - Do not invent features, pricing, revenue, customers, traction, competitor names, market statistics, certifications or compliance claims.
> - Fields marked `[TO CONFIRM]` need the founder's input. Ask; do not guess.

---

## 1. Confirmed Business Facts

### Company
- **Company name**: HealthPoint.lk
- **Industry**: Healthcare technology: website creation and digital platform for healthcare providers
- **Market**: Sri Lanka
- **Main objective**: Become a recognized healthcare website and digital solutions platform in Sri Lanka

### Product concept
HealthPoint.lk lets clinics, doctors and other healthcare businesses create professional websites from **four predefined healthcare website templates**. It is planned as a **multi-tenant platform** (see Section 2 for the planned architecture).

**Standard website structure:**
1. Homepage
2. About Us
3. Services
4. Our Doctors
5. Book an Appointment
6. Contact

**Adaptive content:** The website adapts its sections and layouts to the information each provider supplies. Providers are not forced to show identical sections. For example:
- An individual doctor gets a single-doctor presentation, with no doctor listing.
- A clinic or medical centre with several doctors gets a doctor listing.
- A clinic may offer several medical services.
- A hospital can present departments, facilities and multiple doctors (where the platform supports it).

### Target customers (private healthcare providers in Sri Lanka come first)
- Private medical clinics
- Individual doctors
- Medical centres
- Specialist practices
- Dental clinics
- Other healthcare providers (including hospitals, as the Premium Hospital template direction shows)

### Value proposition
HealthPoint.lk makes professional healthcare websites easier, more accessible and more affordable to create, through specialized templates designed for healthcare providers.

### Core customer problem (confirmed)
Healthcare providers want a professional online presence without having to hire developers themselves and build a website from scratch.

### Brand voice
- **Tone**: Professional and trust-building
- **Audience for marketing**: Doctors, clinic owners, healthcare administrators
- **Languages**: Consider Sinhala, Tamil and English for the Sri Lankan market

### Compliance stance
- Healthcare data privacy, security and the applicable Sri Lankan regulations are important to the business.
- **Do not claim** PDPA compliance, certifications, patient-data security guarantees or Ministry of Health approval unless the founder has verified them.

---

## 2. Planned Product Architecture (designed, NOT confirmed as implemented)

Everything in this section is the **planned design** from product planning discussions. Build status is `[TO CONFIRM]`.

### Multi-tenant platform
- Multiple healthcare providers run independently on one central platform.
- Each provider gets its **own branded website**, potentially on a subdomain under `healthpoint.lk`.
- Example subdomain structure (illustrations only, **not live websites**):
  - `greenclinic.healthpoint.lk`
  - `drname.healthpoint.lk`
  - `dentalcare.healthpoint.lk`

### Four website template directions
1. **Modern Clinic**
2. **Premium Hospital**
3. **Minimal Professional**
4. **Hero Split Premium Clinic**

- The templates must have **genuinely different layouts and structures**, not one design in different colours.
- They should support healthcare businesses of different sizes and types.
- Which template best fits which provider type: [TO CONFIRM]

### Planned website creation workflow
1. Enter healthcare business information.
2. Select one of the four templates.
3. Customize branding, images and content.
4. Preview and publish the website.

### Planned Super Admin Dashboard (HealthPoint.lk team)
- Manage healthcare providers
- Manage websites
- Manage templates
- Manage subscriptions and packages
- Manage platform settings
- Monitor platform activity

### Planned Healthcare Provider Dashboard
- Manage website content
- Manage doctors
- Manage services
- Manage appointments
- Manage images and media
- Manage branding and settings

### Product requirements (planned)
- Multi-tenant architecture
- Independent provider websites
- Responsive desktop and mobile designs
- Four genuinely different templates
- Dynamic website sections
- Scalable architecture
- Centralized platform administration

---

## 3. Unconfirmed Features and Implementation Details

These are **not** existing features. Do not market them unless the founder confirms them.

| Item | Status |
|------|--------|
| Build status of the platform, templates, dashboards and workflow (live, in development, prototype, design only) | [TO CONFIRM] |
| How "Book an Appointment" works: real-time booking, request form, phone/WhatsApp link, or something else. **Do not assume real-time.** | [TO CONFIRM] |
| Appointment notifications (SMS, email, WhatsApp) to provider and/or patient | [TO CONFIRM] |
| Custom domains (for example `greenclinic.lk`) in addition to `healthpoint.lk` subdomains | [TO CONFIRM] |
| Hosting provider and data hosting location | [TO CONFIRM] |
| Payment gateway (for subscriptions and/or appointment payments) | [TO CONFIRM] |
| Business email included for providers | [TO CONFIRM] |
| Multilingual websites (Sinhala / Tamil / English) as a product feature | [TO CONFIRM] |
| Self-serve setup only, or done-for-you setup offered as well | [TO CONFIRM] (the planned workflow suggests self-serve) |
| SEO features (Google Maps / Google Business Profile, meta tags) | [TO CONFIRM] |
| Electronic medical records (EMR) | Not assumed; needs separate confirmation |
| Billing | Not assumed; needs separate confirmation |
| Pharmacy management | Not assumed; needs separate confirmation |
| Laboratory management | Not assumed; needs separate confirmation |
| Telemedicine | Not assumed; needs separate confirmation |

---

## 4. Assumptions Requiring Validation

These are working hypotheses for planning only. Validate them before using them in customer-facing claims.

- Many private healthcare providers in Sri Lanka have no professional website, or an outdated one.
- Cost and technical effort are major barriers to providers getting a website.
- Online appointment booking is a feature providers value.
- Individual doctors and small clinics will be the most price-sensitive segments.
- Sinhala and Tamil content will improve reach and conversion compared with English only.
- Providers will accept a `healthpoint.lk` subdomain rather than insisting on their own domain.
- Pain points beyond "online presence without hiring developers" are **unresearched**.

---

## 5. Missing Information

### Business stage and performance
- **Launch stage**: [TO CONFIRM]
- **Customer count**: [TO CONFIRM]
- **Revenue**: [TO CONFIRM]
- **Traction / pilots / testimonials**: [TO CONFIRM]

### Pricing
- **Pricing model**: [TO CONFIRM]
- **Subscription packages / price points**: [TO CONFIRM]
- **Setup fees, free trial, annual discounts**: [TO CONFIRM]
- **Whether templates or features differ by package**: [TO CONFIRM]

### Goals and metrics
- **Short-term (3-6 months) targets**: [TO CONFIRM]
- **Long-term (1-3 years) targets**: [TO CONFIRM]
- **Key metrics tracked**: [TO CONFIRM]

### Competitors
- **Direct competitors** (healthcare website/SaaS platforms in Sri Lanka): Pending research. Do not invent names.
- **Alternative solutions** (generic website builders, social media pages, directory/channeling listings): Pending research.
- **Traditional website developers / agencies**: Pending research.
- **Our advantages**: [TO CONFIRM after research]

### Sales and acquisition
- **Sales team**: Do not assume one exists. [TO CONFIRM]
- **Existing acquisition channels**: Do not assume any exist. [TO CONFIRM]
- **Marketing budget**: [TO CONFIRM]

### Brand
- **Personality traits / key messages**: [TO CONFIRM]
- **Words to use / avoid**: [TO CONFIRM]
- **Brand assets (logo, colours, tagline)**: [TO CONFIRM]

### Company details
- **Official website URL / status of `healthpoint.lk` domain**: [TO CONFIRM]
- **Legal entity / registration**: [TO CONFIRM]
- **Team size**: [TO CONFIRM]
- **Funding stage**: [TO CONFIRM]
- **Founder background**: [TO CONFIRM]
- **Data hosting location and security measures**: [TO CONFIRM]

---

## 6. Claude's Roles in This Project

- SaaS Growth Strategist
- Healthcare Technology Marketing Director
- B2B Customer Acquisition Specialist
- Product Marketing Manager
- Competitor Research Analyst

## 7. Queued Work (not started; needs founder go-ahead)

1. **Competitor research**: Sri Lankan healthcare website development and healthcare SaaS market, split into direct competitors, alternative solutions and traditional website developers. Use only verifiable sources. No invented names or statistics.
2. **B2B acquisition strategy options**: For Sri Lankan private healthcare providers. Do not assume an existing sales team or channels.

**Current status**: Founder Skills configuration only. No marketing campaigns until the founder approves.
