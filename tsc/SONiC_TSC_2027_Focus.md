# SONiC TSC 2027 Focus: Reliability and Agility

> **Status:** DRAFT for TSC discussion
> **Author:** Eddie Ruan (Microsoft)
> **Contributing organizations:** Microsoft, Google,  Alibaba, and OpenAI
> **Last updated:** 2026-12-19

---

## 1. Executive Summary

SONiC is used in production networks by many large cloud operators. As usage and the number of contributors continue to grow, the community must keep the codebase **reliable** and the development process **agile**.

For 2027, we propose that the SONiC TSC focus on two themes:

| Theme | What it means |
|---|---|
| **Reliability** | Changes must not destabilize cloud deployments. Testing should cover real-world, multi-device behavior. Infrastructure changes should be controlled and thoroughly validated. |
| **Agility** | Shorten the path from pull request to merge, and define an expedited path for vulnerability fixes through deployment. |

The following proposals reflect discussions among contributors from Microsoft, Google, Alibaba, and OpenAI.

---

## 2. Proposed Initiatives

### 2.1 Create Tiger Teams Under Existing Working Groups

**Problem:** Some cross-cutting problems require focused effort from multiple organizations over a limited period. The regular Working Group (WG) cadence may not provide enough flexibility for this work. The Build WG recently created a Tiger Team to accelerate the migration to Bazel. This demonstrated an effective way for the community to organize and deliver focused efforts.

**Proposal:**
- Make **Tiger Teams under existing WGs** the standard way to drive focused, time-bound, cross-organization efforts.
- Use the **Bazel Tiger Team** (Make-to-Bazel build migration) as a reference model.
- **Next step:** Create a **Test Optimization Tiger Team under the Test WG**, with engineers from multiple organizations, to improve test efficiency and coverage.

**Suggested Tiger Team charter elements:**
- Clear objectives and measurable success criteria
- Supervised by WG chairs
- Defined duration, milestones, and regular check-ins with the parent WG and TSC
- A close-out report documenting results, outstanding work, and recommended follow-up

---

### 2.2 Enable Automatic PR Merge

**Problem:** Pull requests with strong reviewer consensus can remain open for a long time while waiting for a manual merge. This delays development.

**Proposal:**
- **Phase 1:** Develop a guarded auto-merge pilot for selected repositories. A pull request would need endorsements from at least two reviewers designated as eligible by their CSPs and must continue to meet repository-specific approval requirements. Each CSP determines which of its engineers may provide endorsements.
- **Phase 2:** Defer any contributor credibility scoring to a sperate TSC discussion.

**Proposed guardrails:**
- All required CI checks must pass, and repository branch-protection and approval requirements must be satisfied before auto-merge.
- Repository maintainers must be able to pause auto-merge or stop a pending merge; they retain the ability to revert a merged change.
- The pilot should be reviewed against agreed measures, such as time to merge and post-merge regressions, before wider adoption.

---

### 2.3 Introduce Chip-Based Emulation for SONiC Testing

**Problem:** Hardware-dependent testing is slow and requires physical resources. This limits how frequently and how broadly we can validate changes.

**Proposal:**
- Bring **chip-based emulation** into SONiC to support nightly and pull-request testing. This proposal would not include publishing SONiC image artifacts or vendor binaries. Vendor binaries would remain within authorized NDA-controlled environments.
- Invite ASIC vendors to propose emulated forwarding capabilities. Use **1,000 packets per second** as an initial discussion target, then validate throughput requirements against representative workloads, including packet sizes and test scenarios.
- Ask the **Dataplane WG** to coordinate requirements, common testing tools, and a limited pilot with participating vendors.

**Expected benefits:**
- Better test efficiency and coverage for every pull request
- Faster release validation with less dependence on hardware availability
- Earlier detection of SAI and SDK regressions during SONiC release validation

---

### 2.4 Define the SONiC Feature List and Roadmap

**Problem:** Features that are not required by cloud deployments can change shared infrastructure and introduce instability into cloud environments.

**Proposal:**
- Define a **SONiC roadmap that prioritizes cloud-required features and infrastructure improvements**.
- Continue to support non-cloud features while ensuring they do not change behavior in the cloud-compatible build or configuration via sonic-mgmt test cases.
- Where compile-time flags are appropriate, disable optional non-cloud features by default in the cloud-compatible build and verify both default and enabled configurations in CI.

**Proposed next steps:**
- Publish a 2027 roadmap identifying cloud-priority features and infrastructure improvements.
- Ask the **Platform WG** to propose the compatibility baseline and feature-isolation approach, including naming conventions, build integration, and CI coverage.
- Add a review checklist item: *“Does this change alter the cloud-compatible build or configuration?”*


---

### 2.5 Expand System-Level Testing

**Problem:** The current **sonic-mgmt** framework primarily tests **individual devices**. Real-world network behavior depends on interactions among multiple devices, which are not fully covered by the existing test suite.

**Proposal:**
- Add **multi-device system-level test cases** alongside existing SONiC test coverage.
- Ask the **Test WG** and Test Optimization Tiger Team (§2.1) to prioritize scenarios—for example, topology changes, failover and recovery, and interactions across devices—and establish baseline coverage and pilot success measures.
- Use chip-based emulation (§2.3) where it can support the selected scenarios; retain hardware testing where emulation is insufficient.

---

### 2.6 Advance Hot Patching and Patch Infrastructure

**Current collaboration:** The Alibaba and Microsoft teams are collaborating through the Platform WG on hot patching and the supporting patch infrastructure.

**Goal:** Enable security vulnerability fixes to be delivered through hot patches before a fully qualified SONiC release image containing those fixes is available.

**Proposed next step:** Continue the work through the Platform WG, defining the pilot scope and how hot patches will be validated and coordinated with the full-image release process.


---

## 3. Expected Outcomes

| Initiative | Reliability | Agility |
|---|:---:|:---:|
| Tiger Teams under WGs | ✓ | ✓ |
| Auto PR merge | | ✓ |
| Chip-based emulation | ✓ | ✓ |
| Feature roadmap & cloud compatibility | ✓ | |
| System-level testing | ✓ | |
| Hot patching & patch infrastructure | ✓ | ✓ |

Taken together, these initiatives aim to:
- Make SONiC development more efficient
- Strengthen collaboration across CSPs
- Speed up testing and release validation across the community
- Protect the stability of cloud deployments

---

### TSC Decisions Requested

For discussion, the TSC is asked to:

1. Provide direction on establishing a Test Optimization Tiger Team under the Test WG.
2. Decide whether to develop a guarded auto-merge pilot for selected repositories; defer any contributor credibility scoring to a separate discussion.
3. Ask the Dataplane WG to coordinate with ASIC vendors on emulation requirements and a limited testing pilot.
4. Ask the Platform WG to propose a cloud-compatibility baseline and a framework for isolating optional features.
5. Ask the Test WG to prioritize multi-device scenarios and define success measures for expanded system-level testing.
6. Support the ongoing Platform WG collaboration between Alibaba and Microsoft on hot patching, and ask the WG to define a validated pilot and how it will support expedited vulnerability fixes and deployment tracking.

---

## Contributors

| Organization | Contact |
|---|---|
| Microsoft | Eddie Ruan, Ying Xie |
| Google | Bhagat Janarthanan |
| Alibaba | Xuemei Shi |
| OpenAI | Guohan Lv |
