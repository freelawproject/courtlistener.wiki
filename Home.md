## Welcome

This Wiki serves a source of documentation of common administrative and maintenance tasks on CourtListener. It also contains a variety of development related resources.

This is a wiki! That means that it is a LIVE document. This will only work if we all contribute. Be bold! Fix things, add new pages, re-organize things, make this useful! 

## Suggest a page

Think there's something missing below? Wish you understood something? Tell somebody that you wish a page existed, or simply edit a page to make a link to [the new page template][new]. You may be told to write it yourself, or maybe somebody else will do it for you. Either way, we know it's needed, and even that is progress.

## Maintenance tasks for FLP Staff

### For Users
 - [I can't log in, but I changed my password][username-vs-email]
 - [My email address is blocked][blocked-emails]
 - [I can't log in after changing my email address][changed-email]
 - [Can I change my username?][username]
 - [How to handle disputed membership payments][d-mem]
 - [I leaked my API token. Help!][token]
 - [How to block API access][block-api]

[username-vs-email]: https://github.com/freelawproject/courtlistener/wiki/Helping-people-with-sign%E2%80%90in-and-email-problems#cant-sign-in-despite-resetting-password
[blocked-emails]: https://github.com/freelawproject/courtlistener/wiki/Helping-people-with-sign%E2%80%90in-and-email-problems#blocked-email-addresses
[changed-email]: https://github.com/freelawproject/courtlistener/wiki/Helping-people-with-sign%E2%80%90in-and-email-problems#email-changed-incorrectly
[username]: https://github.com/freelawproject/courtlistener/wiki/Helping-people-with-sign%E2%80%90in-and-email-problems#user-wants-to-change-their-username
[d-mem]: https://github.com/freelawproject/courtlistener/wiki/How-to-handle-disputed-memberships
[token]: https://github.com/freelawproject/courtlistener/wiki/How-to-update-an-API-token
[block-api]: https://github.com/freelawproject/courtlistener/wiki/How-to-block-a-user's-API-access

### For @recap.email

 - [@recap.email didn't capture a notification. Help?][re-fail]

[re-fail]: https://github.com/freelawproject/courtlistener/wiki/@recap.email-didn't-capture-an-email-from-PACER.-Help%3F

### For dockets

 - [Merging two dockets][merge]

[merge]: https://github.com/freelawproject/courtlistener/wiki/Clean-up-user-related-data-from-a-case

### For Payments
 - [Stripe emailed to say a payment is disputed][disputed-payment]

[disputed-payment]: https://github.com/freelawproject/courtlistener/wiki/Payment-and-Donation-Tasks#a-payment-is-disputed

### For Servers
 - [Fixing an outage][outage]
 - [Fixing a WAF blockage][waf]
 - [Blocking ASN in AWS WAF][asn-block]

[outage]: https://github.com/freelawproject/courtlistener/wiki/Handling-an-Outage-if-Things-Are-Down
[waf]: https://github.com/freelawproject/courtlistener/wiki/How-to-diagnose-a-user-that's-blocked-by-the-WAF-Cloudfront
[asn-block]: https://github.com/freelawproject/courtlistener/wiki/Blocking-ASN-in-AWS-WAF

### For Replication
 - [Setting up a new replica for a customer][new-db]
 - [Adding a new table to a replica][new-table]
 - [Terminating replication for a customer][stop-r]

[new-db]: https://github.com/freelawproject/courtlistener/wiki/Setting-up-Replication-for-a-new-Customer
[new-table]: https://github.com/freelawproject/courtlistener/wiki/Adding-a-new-table-to-the-replication-server
[stop-r]: https://github.com/freelawproject/courtlistener/wiki/Stopping-client-replication-services-upon-contract-termination


### For Data
 - [Removing a sealed document or handling a redacted one][redact]
 - [Importing Harvard Data][cap]

[redact]: https://github.com/freelawproject/courtlistener/wiki/Sealing-or-redacting-a-document-on-CourtListener
[cap]: https://github.com/freelawproject/courtlistener/wiki/Importing-Harvard-Data


## Developer documentation

 - [Developer documentation][docs]
    - [Managing dependencies][dep]
    - [Testing CourtListener][tests]
    - [Working with Celery][celery]
    - [The Development DB][devdb]
    - [New Frontend Architecture][front]
    - [Developing with Claude Code][claude]
 - [Database migrations][dbm]

[docs]: https://github.com/freelawproject/courtlistener/wiki/Getting-Started-Developing-CourtListener
[dbm]: https://github.com/freelawproject/courtlistener/wiki/Database-migrations
[dep]: https://github.com/freelawproject/courtlistener/wiki/Managing-dependencies
[tests]: https://github.com/freelawproject/courtlistener/wiki/Automated-tests-on-CourtListener
[celery]: https://github.com/freelawproject/courtlistener/wiki/Working-with-Celery-on-CourtListener
[devdb]: https://github.com/freelawproject/courtlistener/wiki/The-CourtListener-Development-Database
[front]: https://github.com/freelawproject/courtlistener/wiki/New-Frontend-Architecture
[claude]: https://github.com/freelawproject/courtlistener/wiki/Developing-with-Claude-Code

## Architecture

 - [The Architecture][new]

[new]: https://github.com/freelawproject/courtlistener/wiki/_new

## Join the Discussion

 - Check out the [Discussion][dis] forum to learn and answer questions on CourtListener.

[dis]: https://github.com/freelawproject/courtlistener/discussions