# Node Form Variants — How to Use (vforms)

This guide describes how to create, edit, and apply form variants for a content type.

## Concepts

- **Variant**: A named layout definition for a node edit form (fields included, ordering, and grouping).
- **Component**: A field or extra form element (e.g., “Authoring information”, “Revision information”, module-provided widgets).
- **Group**: A simple fieldset-like container that holds child components and moves with them.

## 1) Create a variant

1. Go to **Administration → Structure → Content types**.
2. For the target content type, open the vforms page (Manage form variants).
3. Click **Add variant**.
4. Enter:
   - **Label** (human readable)
   - **Variant machine key** (used in URL; keep stable)
5. Save.

After creation, you will be taken to:

`admin/structure/types/manage/%type/vforms/%variant/edit`

## 2) Reorder fields / show-hide fields

On the variant edit page you can:

- Drag rows to reorder (fields and extra fields).
- Toggle whether a field is included in the variant.
- Save to persist the layout.

Notes:
- If you see “weights” instead of drag handles, switch back to drag mode (depending on the UI toggle provided on that screen).

## 3) Create groups and move fields into them

1. On the variant edit page, use **Create group** (footer action).
2. Provide a group label and save/confirm.
3. A group row appears in the table.
4. Drag fields into the group; grouped items become children of that group row.
5. Drag the entire group row to reposition it; children move with it.

### Group fieldset behavior: open / closed / locked open

Each group header row contains an inline radio control:

- **closed**
  - Group is collapsible and initially collapsed.
- **open**
  - Group is collapsible and initially expanded.
- **locked open**
  - Group is always open and not collapsible.

This affects how the group is rendered on the actual node edit form.

## 4) Using a variant on node forms

How a variant is selected depends on your site workflow and how you link to forms. Common approaches:

- Use a dedicated URL that includes the variant key (if your site provides such routes).
- Provide an “Edit using variant” link (common when used with dialogs).
- Configure per-role or per-context logic (if implemented in your site build).

If your site uses the vforms dialog route, the editor opens in a jQuery UI dialog and updates the node form via AJAX.

## 5) Export / Import (Configuration Management)

Variants are stored as Backdrop config and can be moved between environments:

1. Go to **Administration → Configuration management**
2. Export active configuration (or use staging workflow)
3. Look for config items like:
   - `vforms.node.<bundle>`
4. Import on the target site.

Tip (SQL lookup):
```sql
SELECT name FROM config WHERE name LIKE 'vforms.%';