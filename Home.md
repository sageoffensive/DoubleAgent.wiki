# DoubleAgent

**Agent A (Burp extension) → human hacker → Agent B (AI teammate)**

DoubleAgent is a two-part toolkit for authorized web security testing.

- **Agent A** lives in Burp Suite. It sees proxy traffic, enforces scope, sends requests, and owns findings and evidence.
- **The hacker** sets scope, gives the objective, reviews evidence, answers questions, and approves sensitive actions.
- **Agent B** runs in a browser or macOS app. It plans with your chosen model and uses controlled tools exposed by Agent A.

![Agent A passes Burp evidence through the human hacker to Agent B](https://raw.githubusercontent.com/sageoffensive/DoubleAgent/main/docs/images/doubleagent-hero.png)

## Start here

1. [Install Agent A and Agent B](Installation)
2. [Add a model connection](Configuration)
3. [Run your first authorized workflow](Operator-Workflows)

> Use DoubleAgent only on systems you own or are explicitly authorized to test.
