# Fix: Invoice Line Name Override Lost on Confirm

## Problem

In Odoo 18, when a user manually edits the **Description (name)** field on an invoice line in draft state, the manual value is **overwritten** when the invoice is confirmed (`action_post`). This happens because the `_compute_name()` method on `account.move.line` recalculates the name from the product during confirmation.

---

## Root Cause

The field `name` on `account.move.line` is a **computed field with `store=True`**. When `action_post` is called, Odoo triggers a recompute cycle that calls `_compute_name()`, which regenerates the name from product data — discarding any manual edits.

---

## Solution: Automated Actions + Helper Field

### Overview

Use a **custom helper field** (`x_manual_name`) to capture the user's manual edit, then restore it after the compute runs on confirmation.

### Step 1: Add a Custom Field

Add a field `x_manual_name` (type: `Char`) on the `account.move.line` model.

This can be done via:
- **Settings > Technical > Database Structure > Fields** (Developer Mode), or
- A minimal custom module

### Step 2: Automated Action #1 — Capture Manual Edit

| Setting              | Value                                      |
|----------------------|--------------------------------------------|
| **Model**            | `account.move.line`                        |
| **Trigger**          | On Update of `name`                        |
| **Before Update Filter** | `[('move_id.state', '=', 'draft')]`   |
| **Action Type**      | Execute Python Code                        |

**Python Code:**

```python
for rec in records:
    if rec.product_id and rec.name and rec.name != rec.x_manual_name:
        rec.x_manual_name = rec.name
```

> The condition `rec.name != rec.x_manual_name` prevents an infinite loop when the compute itself writes to `name`.

### Step 3: Automated Action #2 — Restore After Confirm

| Setting              | Value                                      |
|----------------------|--------------------------------------------|
| **Model**            | `account.move`                             |
| **Trigger**          | On Update of `state`                       |
| **Action Type**      | Execute Python Code                        |

**Python Code:**

```python
for rec in records:
    if rec.state == 'posted':
        for line in rec.invoice_line_ids:
            if line.x_manual_name:
                line.name = line.x_manual_name
```

This fires **after** `action_post` completes (including all recomputes), so the restored value persists.

---

## Alternative Considered: Single Automated Action (No Extra Field)

**Not feasible.** Without a storage field, there is no way to retrieve the original manual value after the compute has already overwritten it. The compute runs synchronously during `action_post`, so by the time any post-confirm trigger fires, the manual name is already gone.

---

## Alternative: Custom Module Override

Instead of automated actions, a custom module can override `_compute_name()` directly:

```python
from odoo import models, fields, api

class AccountMoveLine(models.Model):
    _inherit = 'account.move.line'

    x_manual_name = fields.Char(string="Manual Name Override")

    def write(self, vals):
        if 'name' in vals and self.env.context.get('from_ui'):
            for rec in self:
                if rec.move_id.state == 'draft' and rec.product_id:
                    vals_copy = dict(vals)
                    rec.x_manual_name = vals_copy['name']
        return super().write(vals)

    @api.depends('product_id', 'product_uom_id')
    def _compute_name(self):
        super()._compute_name()
        for line in self:
            if line.x_manual_name:
                line.name = line.x_manual_name
```

> This approach is **more robust** than automated actions because it intercepts the compute directly rather than relying on timing.

---

## Key Takeaways

1. **A helper field is required** — there is no way to preserve the manual override without storing it separately.
2. **Automated actions work** but require careful loop prevention (`name != x_manual_name` check).
3. **A custom module override** of `_compute_name()` is the most reliable approach.
4. Both solutions require **Developer Mode** or a custom addon.

---

*Document generated: 2026-03-12*
