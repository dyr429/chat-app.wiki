# ART - Email Template

## Problem Statement

Users of ART will receive E-mail notifications for lots of activities.
Such as new RCS configuration was registered, a release has been
approved or a release has been rejected .,etc. 

The previous E-mail notification template has two issues:

-   Email reflects many insights and parameters, but previous email
    format is simple and lack of highlighting of key contents. 

-   Previous email template use in-line CSS, which leads to fixed and
    stand-alone style for each individual email. When we want to apply
    changes to all email template(e.g. update slack channel link), It
    takes unnecessary efforts. 

Screenshot of an previous ART notification E-mail:

![](media/image1.png)

## Requirement

-   New E-mail template design, which provides clear view of key content
    and parameters.

-   Remove in-line style CSS so that all email styles can be managed at
    a single place.

## Design

The new E-mail template design follows acclaimed PayPal internal email
design.

Example screenshot:

 ![](media/image2.png)

#### Theme

ART has over 10 emails templates for different activities, some of them
may need immediate attention and some may be routine notifications.

To provide quick and clear information about the types of email. We
introduce 4 themes. Header, gist at a glance and email body border will
appear in same color. 

Below are the 4 themes color and which email template they applied to.

**-Default**: 

![](media/image3.png)

Request for Approval

Request for Approval with exception

Calendar event

Calendar event change

Pending release daily reminder

request for RCS change

**-Reject:**

![](media/image4.png)

Request Rejected

**-Success:**

![](media/image5.png)

Request completed

Sign-off successfully

One box sign off completed

RCS successfully registered

Pull request registered 

**-Warning**

![](media/image6.png)

All state Closing

Pending release sign off closing

pending release final reminder

**Gist at a glance**

Inspired by PayPal internal email, the gist at a glance is a new section
that designed for quick information retrieval. For each email, there
will be a 

sentence at the beginning of email body with larger font to summarize
the gist of this email. 

#### Footer

We added a universal footer to all email template, and including a link
to ART slack channel.

## Code Structure

We have removed in-line CSS from all templates, email templates now
share the same CSS file. To modify styles for all email, simply change
styles in resources/templates/STYLES.rm

Footer and header are also use modular design, and inject to each
template dynamically. 

Pull
request: <https://github.paypal.com/ART-R/artcontrollerserv/pull/362/commits/065072e02c2f68c99fecf09141d427717696bdf0>

CSS file for all email
template: [artcontrollerservService/src/main/resources/templates/STYLES.vm](https://github.paypal.com/ART-R/artcontrollerserv#diff-797f06ab9c0e84fbeea8f04aa8af2e7925db1bca261bff4b499a6e6fac2df0b5)
