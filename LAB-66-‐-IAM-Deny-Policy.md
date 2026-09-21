<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔐 IAM Deny Policy in OCI</h1>
<h2>📖 Overview</h2>
<p>Oracle Cloud Infrastructure (OCI) Identity and Access Management (IAM) traditionally works on a <strong>default-deny, explicit-allow</strong> model — access is granted only through <code>allow</code> policy statements. 🧩</p>
<p><strong>IAM Deny Policies</strong> flip that around: they let administrators write explicit <code>deny</code> statements that <strong>block</strong> specific actions, even if another policy would otherwise allow them. Think of it as a security override switch. 🛑</p>
<blockquote>
<p>⚠️ <strong>Deny policies always win.</strong> If a deny statement and an allow statement conflict, the deny statement takes precedence.</p>
</blockquote>
<p>This feature is part of OCI's broader Zero Trust strategy, and is designed for large, multi-compartment tenancies where teams need tighter, more explicit guardrails. 🏢🔒</p>
<hr>
<h2>✨ Why Use Deny Policies?</h2>

Benefit | Description
-- | --
🚪 Opt-In Protection | Disabled by default — must be deliberately enabled by a tenancy admin
🎯 Precise Restriction | Block specific actions/resources even for otherwise-privileged users
🧱 Stronger Guardrails | Root/tenancy admins can enforce broad, tenancy-wide restrictions
🔁 Delegation Control | Prevent child compartment admins from doing things you don't want them to
✅ Compliance Friendly | Makes it easier to prove least-privilege enforcement


<pre><code class="language-text"># ✅ Only allow this group to create ALLOW policies (not deny)
allow group SampleGroup to manage policies in tenancy where sets-equal(target.policy.type, 'allow')
</code></pre>
<blockquote>
<p>⚠️ Note: Use <code>sets-equal</code> or <code>!=</code> for this comparison in allow policies — a plain <code>=</code> won't behave as expected since a policy can contain both allow and deny statements.</p>
</blockquote>
<hr>
<h2>✅ Best Practices</h2>
<ul>
<li>🚦 <strong>Start narrow.</strong> Apply deny policies to specific compartments/groups before going tenancy-wide.</li>
<li>🔐 <strong>Protect the deny-policy authors list.</strong> Limit who can create/edit deny policies using <code>target.policy.type</code>.</li>
<li>🧯 <strong>Never delete the default system deny policy</strong> created during setup.</li>
<li>🔔 <strong>Enable change notifications</strong> for deny policies.</li>
<li>🧑‍🤝‍🧑 <strong>Remember the admin exemption</strong> — the default administrators group is always exempt, so don't rely on denying them as a security boundary.</li>
<li>📚 <strong>Document every deny policy</strong> — since they silently override allow policies, undocumented deny rules can cause confusing troubleshooting sessions later. 🕵️</li>
</ul>
<hr>
<h2>⚠️ Known Considerations</h2>
<ul>
<li>Enabling IAM Deny is <strong>irreversible</strong> through the Console.</li>
<li>Metaverb inversion (see above) is the #1 source of confusion — double check whether you meant to deny just one level or the whole hierarchy.</li>
<li>Admins in <strong>child compartments</strong> can write deny policies that block <strong>parent-level</strong> access — plan your compartment hierarchy and permissions carefully.</li>
<li>Review Oracle's official <strong>Known Issues</strong> page for deny policies (tag-based deny policies &amp; dynamic group identifiers have some edge cases).</li>
</ul>
<hr>
<h2>📚 References</h2>
<ul>
<li><a href="https://docs.oracle.com/en-us/iaas/Content/Identity/policysyntax/denypolicies.htm">OCI Documentation – Deny Policies</a></li>
<li><a href="https://blogs.oracle.com/cloud-infrastructure/announcing-support-for-iam-deny-policies-in-oci">OCI Blog – Announcing Support for IAM Deny Policies</a></li>
</ul>
<hr>
<p><em>🖊️ Last updated: September 2026</em></p></body></html><!--EndFragment-->
</body>
</html># 🔐 IAM Deny Policy in OCI

## 📖 Overview

Oracle Cloud Infrastructure (OCI) Identity and Access Management (IAM) traditionally works on a **default-deny, explicit-allow** model — access is granted only through `allow` policy statements. 🧩

**IAM Deny Policies** flip that around: they let administrators write explicit `deny` statements that **block** specific actions, even if another policy would otherwise allow them. Think of it as a security override switch. 🛑

> ⚠️ **Deny policies always win.** If a deny statement and an allow statement conflict, the deny statement takes precedence.

This feature is part of OCI's broader Zero Trust strategy, and is designed for large, multi-compartment tenancies where teams need tighter, more explicit guardrails. 🏢🔒

## ✨ Why Use Deny Policies?

| Benefit | Description |
|---|---|
| 🚪 **Opt-In Protection** | Disabled by default — must be deliberately enabled by a tenancy admin |
| 🎯 **Precise Restriction** | Block specific actions/resources even for otherwise-privileged users |
| 🧱 **Stronger Guardrails** | Root/tenancy admins can enforce broad, tenancy-wide restrictions |
| 🔁 **Delegation Control** | Prevent child compartment admins from doing things you don't want them to |
| ✅ **Compliance Friendly** | Makes it easier to prove least-privilege enforcement |

## ⚙️ How It Works

- Deny policies use the **same syntax** as allow policies, except statements start with the `deny` keyword instead of `allow` (or its synonyms `admit` / `endorse`).
- Deny statements are evaluated **before** allow statements — 🚫 deny-first evaluation.
- Deny policies reuse existing meta-verbs: `manage`, `use`, `read`, `inspect`.

### 🧠 Metaverb Inversion — Important Gotcha!

For **allow** policies, permissions are cumulative from low → high:

```
inspect → read → use → manage
```

Granting `manage` automatically includes `use`, `read`, and `inspect`. ✅

For **deny** policies, it works the **opposite** way:

- Denying `manage` does **NOT** automatically deny `read`, `use`, or `inspect`. 😬
- Denying `inspect` **DOES** deny everything above it too (`read`, `use`, `manage`), since you can't do the higher actions without the lower one.

```
❌ Only blocks delete/manage-level actions — read access still works
deny group SampleGroup to manage buckets in tenancy
```

```
🔒 Blocks EVERYTHING — inspect, read, use, and manage
deny group SampleGroup to inspect buckets in tenancy
```

💡 **Tip:** If you want to fully lock a resource down, deny at the `inspect` level, not `manage`.

You can also deny very specific permission strings, just like allow policies:

```text
deny group SampleGroup to { BUCKET_INSPECT } in tenancy
```

## 🛡️ Account Lockout Prevention

Broad deny policies can be dangerous — a badly written one can lock out *everyone*, including admins! 😱

```text
deny any-user to inspect any-resource in compartment X
```
The above would block **all** access to compartment X, including for the person who wrote it.

✅ **Safety net:** The **default administrators group** in the default domain is **always exempt** from deny policies. This guarantees there's always a way back in if something goes wrong.

## 🏗️ How to Create a Deny Policy in OCI

### Step 1️⃣ — Enable the IAM Deny Policy Feature

Deny policies are **disabled by default** and must be turned on once per tenancy.

1. Go to **Identity & Security → Policies** in the OCI Console.

<img width="959" height="437" alt="image" src="https://github.com/user-attachments/assets/52cd9ce2-693a-43b2-8fa0-f34099293826" />

2. From the **Actions** menu, select **Policy Settings**.

<img width="959" height="377" alt="image" src="https://github.com/user-attachments/assets/bd932e0a-aff2-4dee-b9e5-956fdd466a32" />

3. Click **Enable IAM Deny Policy**.
4. ⚠️ **Read carefully:** enabling this feature is **permanent** — it cannot be turned off once enabled. You can only restrict it further with additional deny policies.
5. Confirm by selecting **Enable**.

<img width="767" height="425" alt="image" src="https://github.com/user-attachments/assets/40d5d4f2-729d-43ca-a3ca-7538abcc51a8" />

6. When prompted, select **Yes** to let OCI automatically create a default system deny policy:

```text
deny any-user to manage policies in tenancy where all {
  target.policy.type='deny',
  request.principal.id!='[your-ocid]'
}
```
<img width="768" height="202" alt="image" src="https://github.com/user-attachments/assets/c5e52083-3366-44a9-bb67-b548606c275f" />

   This default policy ensures that **only** the admin who enabled the feature and members of the default administrators group can author further deny policies. 🔑

> 🚨 **Do not delete this default system policy** — it's your primary guardrail against accidental or unauthorized deny-policy sprawl.

### Step 2️⃣ — Write Your Deny Statement

Deny statements follow this general pattern:

```text
deny <subject> to <metaverb> <resource-type> in <scope> [where <conditions>]
```

**Examples:**

```text
# 🚫 Block a group from deleting/managing compute instances in a compartment
deny group DevTeam to manage instances in compartment Production

# 🚫 Fully block a group from touching object storage buckets
deny group Contractors to inspect buckets in tenancy

# 🚫 Restrict who can author deny policies themselves
deny group SampleGroup to manage policies in tenancy where target.policy.type = 'deny'
```

### Step 3️⃣ — Create the Policy in the Console

1. Navigate to **Identity & Security → Policies**.
2. Select the compartment where you want the policy to apply.
3. Click **Create Policy**.
4. Give it a **name** and **description** 📝.
5. Toggle to the **manual editor** (or policy builder, if available) and paste your `deny` statement(s).

<img width="959" height="289" alt="image" src="https://github.com/user-attachments/assets/c8968948-0950-405d-bb78-5ec82e995864" />
<img width="944" height="248" alt="image" src="https://github.com/user-attachments/assets/ccf488d8-3154-4a13-9d7b-58c127ae106f" />

6. Click **Create**.

**Results:** ✅ The policy details page shows the OCID, the compartment it applies to, and the creation date.

### Step 4️⃣ — Verify & Test

- 🔍 Test the affected actions with a non-admin account to confirm the deny statement behaves as expected.
- 🔔 Consider enabling **notifications** for deny policy changes so you're alerted to any modifications.
- 🧪 Start with a narrow scope (specific compartment/group) before expanding tenancy-wide.

## 🧩 Context Variable: `target.policy.type`

Use this variable to control **who can create which type of policy** (allow vs. deny):

| Key | Value | Description |
|---|---|---|
| `target.policy.type` | `allow` / `deny` | Identifies whether a policy statement is an allow or deny type |

```text
# ✅ Only allow this group to create ALLOW policies (not deny)
allow group SampleGroup to manage policies in tenancy where sets-equal(target.policy.type, 'allow')
```

> ⚠️ Note: Use `sets-equal` or `!=` for this comparison in allow policies — a plain `=` won't behave as expected since a policy can contain both allow and deny statements.

## ✅ Best Practices

- 🚦 **Start narrow.** Apply deny policies to specific compartments/groups before going tenancy-wide.
- 🔐 **Protect the deny-policy authors list.** Limit who can create/edit deny policies using `target.policy.type`.
- 🧯 **Never delete the default system deny policy** created during setup.
- 🔔 **Enable change notifications** for deny policies.
- 🧑‍🤝‍🧑 **Remember the admin exemption** — the default administrators group is always exempt, so don't rely on denying them as a security boundary.
- 📚 **Document every deny policy** — since they silently override allow policies, undocumented deny rules can cause confusing troubleshooting sessions later. 🕵️

## ⚠️ Known Considerations

- Enabling IAM Deny is **irreversible** through the Console.
- Metaverb inversion (see above) is the #1 source of confusion — double check whether you meant to deny just one level or the whole hierarchy.
- Admins in **child compartments** can write deny policies that block **parent-level** access — plan your compartment hierarchy and permissions carefully.
- Review Oracle's official **Known Issues** page for deny policies (tag-based deny policies & dynamic group identifiers have some edge cases).