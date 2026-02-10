## Overview

AWS WAF supports blocking traffic based on Autonomous System Numbers (ASNs), enabling you to restrict requests from specific network providers, such as hosting services, VPNs, or known abuse sources, without maintaining large IP allowlists or denylists.

ASNs are unique identifiers assigned to large internet networks operated by organizations like ISPs, enterprises, universities, and government agencies. Using ASN match statements, you can allow or block traffic at the network level rather than managing individual IP addresses. This approach is generally more stable and easier to maintain than IP-based rules, since ASN ownership changes far less frequently than IP ranges.

## How It Works

AWS WAF determines a request’s ASN based on its IP address. By default, it evaluates the IP address from which the web request originates.

An ASN match statement compares the request’s ASN against the list of ASNs defined in the rule. If a match is found, the statement evaluates to true and the rule’s configured action is applied.

ASN match statements can be combined with other conditions (such as `AndStatement`, `OrStatement`, and `NotStatement`) to build more granular logic. For example, you can block traffic from a specific ASN while allowing requests to certain URL paths.

## Creating Rules

AWS WAF provides two ways to define rules:

* Visual Builder: The AWS WAF console offers an interface where you can select statement types, actions, and conditions from dropdowns. This works well for simple rules, for example, a straightforward ASN block with no additional conditions. It's easier to understand at a glance and doesn't require familiarity with the JSON schema.

* JSON Rule Editor: For complex rules involving nested logic, the JSON editor is the better choice. The visual builder can become difficult to navigate when you have multiple nested conditions, and it's easy to misconfigure the logic. With JSON, you have full control over the rule structure, it's easier to review in pull requests, and you can copy/paste rules between environments.

> [!NOTE]
> If your rule is a single condition with an action (e.g., "block ASN 14061"), the console UI is perfectly fine. Once you start combining two or more conditions with AND/OR/NOT logic, switch to the JSON editor — it will save you time and reduce the chance of misconfiguration.

> [!TIP]
> You can start building a rule in the visual editor, then switch to the JSON tab to see the generated JSON. This is a good way to learn the JSON format.

## Rule Structure

### Basic ASN Block Rule

The simplest form blocks all traffic from one or more ASNs:

```json

{
    "Name": "block_asn_example",
    "Priority": 10,
    "Statement": {
        "AsnMatchStatement": {
            "AsnList": [
                14061
            ]
        }
    },
    "Action": {
        "Block": {}
    },
    "VisibilityConfig": {
        "SampledRequestsEnabled": true,
        "CloudWatchMetricsEnabled": true,
        "MetricName": "block_asn_example"
    }
}

```

## ASN Block with Path Exclusions

In some cases you want to block an ASN but allow traffic to specific URL paths. This uses an AndStatement combining the ASN match with a NotStatement containing the excluded paths.

Logic: `Block if (request is from ASN) AND (request path is NOT in the exclusion list)`


```json
{
    "Name": "blocked_asn_list_with_exclusions",
    "Priority": 10,
    "Statement": {
        "AndStatement": {
            "Statements": [
                {
                    "AsnMatchStatement": {
                        "AsnList": [
                            14061
                        ]
                    }
                },
                {
                    "NotStatement": {
                        "Statement": {
                            "OrStatement": {
                                "Statements": [
                                    {
                                        "ByteMatchStatement": {
                                            "SearchString": "/api/rest/",
                                            "FieldToMatch": { "UriPath": {} },
                                            "TextTransformations": [
                                                { "Priority": 0, "Type": "NONE" }
                                            ],
                                            "PositionalConstraint": "STARTS_WITH"
                                        }
                                    },
                                    {
                                        "ByteMatchStatement": {
                                            "SearchString": "/c",
                                            "FieldToMatch": { "UriPath": {} },
                                            "TextTransformations": [
                                                { "Priority": 0, "Type": "NONE" }
                                            ],
                                            "PositionalConstraint": "STARTS_WITH"
                                        }
                                    },
                                    {
                                        "ByteMatchStatement": {
                                            "SearchString": "/podcast",
                                            "FieldToMatch": { "UriPath": {} },
                                            "TextTransformations": [
                                                { "Priority": 0, "Type": "NONE" }
                                            ],
                                            "PositionalConstraint": "STARTS_WITH"
                                        }
                                    }
                                ]
                            }
                        }
                    }
                }
            ]
        }
    },
    "Action": {
        "Block": {}
    },
    "VisibilityConfig": {
        "SampledRequestsEnabled": true,
        "CloudWatchMetricsEnabled": true,
        "MetricName": "blocked_asn_list"
    }
}
```
