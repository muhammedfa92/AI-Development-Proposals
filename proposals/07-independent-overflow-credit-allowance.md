# Independent Overflow Credit Allowance

## Problem

When a weekly AI usage allowance is exhausted shortly before its scheduled reset, purchasing or activating additional usage can be confusing if the supplemental allowance interacts with the regular allowance's reset schedule.

## Proposal

Offer a separate, optional overflow allowance with its own one-week validity period. Activation should be available when the regular weekly allowance is exhausted. It should not alter the regular allowance's reset date or cause remaining regular usage to be lost.

## Suggested rules

1. The overflow allowance becomes active when the user explicitly activates it after exhausting the regular weekly allowance.
2. Its validity lasts seven days from activation, independently of the ordinary weekly reset schedule.
3. Overflow credits are used only while the regular weekly allowance is exhausted.
4. When the regular weekly allowance resets, consumption of overflow credits pauses automatically.
5. If the regular allowance is exhausted again before the overflow allowance expires, overflow consumption resumes automatically.
6. Clearly display the remaining balance, expiration time, current source of usage, and any purchase cost.

## Illustrative example

A user exhausts their weekly allowance on Tuesday, one day before the normal Wednesday reset. They activate a one-week overflow allowance. The overflow balance covers Tuesday's remaining work. On Wednesday, the normal allowance resets and becomes the primary source again. If the normal allowance runs out before the following Tuesday's overflow expiration, the remaining overflow credits become available again.

The overflow allowance should be optional, with clear expiry and billing terms. It must not be presented as an unlimited reset or an existing product feature.

Status: product feature proposal.
