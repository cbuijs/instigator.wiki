Welcome to the DNS-Instigator wiki!

Features/Highlights:
* Full featured caching DNS forwarder/proxy, including prefetching.
* Filtering based on Domain, IP, Network/Subnet, AS-Numbers, Number of dots and Regex. Both Queries/Requests and Answers/Responses.
* Filter based on randomness of domain (potential blocking DGA generated domains).
* Filter based on Queries/Requests or Answers/Responses or Both.
* Key element is to not "leak" any information based on filtering.
* Key element is to answer as compact as possible Answers/Responses to DNS Clients (But can be Full).
* TTL Normalization and steering.
* Query/Request Normalization (block weird/broken requests).
* RRSET Normalization.
* Response Generator (Synthesize Answers/Responses).
* Round-Robin support for Answers/Responses and Forwarders.
* Full control on/of Rebinding attacks.
* CNAME Collapsing (not Flattening). Collapse CNAMEs into Address answers/responses for compactness/simplicity.
* Minimal Responses (Strip everything except Query and Answer sections of Answers/Responses).
* Aliasing, Redirecting and Randomization of answers/responses, both filtered and unfiltered.
* Block IPv4 or IPv6 based requests/replies.
* Quick-response based on parent-domain responses (parent = NXDOMAIN then sub-domains as well).
* SafeDNS feature for checking A/AAAA answers parallel against multiple forwarders, testing if answers belong to same ASN's.

Work in progress, use at own risk.