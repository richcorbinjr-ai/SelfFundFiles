# Self Fund — File System (Interactive Site)

Interactive prototype of the Self Fund file system, rebuilt from the updated **Flow Chart on Files**. Open `index.html` in a browser or host on GitHub Pages.

## Hierarchy

```
CLIENT (Company)  →  YEAR  →  PROJECT(s)  →  ┌─ Client Files — Complete
 "ABC Company"      "2027"   "Health Plan      ├─ Client Files Shared with Vendor
                              2027"             ├─ Bids
                                                └─ Bids Presented to Client
```

A company can have **multiple projects per year** (Health, Ancillary, Insurance, etc.). Projects show the **company name** and **renewal date**, and any folder list can be **sorted by company name or renewal date**.

## The four folders (and the rules they implement)

1. **Client Files — Complete** — the master folder. The **client creates** files here; the **broker and Site Admin can also access and add** files. (Rule 1)
2. **Client Files Shared with Vendor** — the broker **pushes/copies** complete files here for vendors. (Rule 2) Vendors view this set to prepare a bid. (Rule 3)
3. **Bids** — vendors **upload bids** here. Broker and Site Admin see all bids (organized by vendor type); **each vendor sees only their own**. (Rule 4)
4. **Bids Presented to Client** — the broker **selects which bids** to present; only these reach the client's view. (Rule 5)

All four folders live under the project. (Rule 6) Client → Year → Project, with multiple projects per year. (Rule 7)

## Roles (top-right switcher)

- **Site Admin** — full access to everything, same controls as the broker.
- **Broker** (gatekeeper) — all four folders; adds to Complete Files, pushes to Shared with Vendor, presents bids to the client.
- **Client** — Complete Files (their master, shared with broker + admin) and Bids Presented to You.
- **Vendor** — Client Files Shared with You (to prepare a bid) and Bids (upload; sees only their own).

## Navigation & sorting

- **Left file tree** — Client → Year → Project, collapsible, searchable, with red new-document badges at each level. Projects show coverage + renewal date.
- **Sort bar** — on any project list, sort by **Company name** or **Renewal date**.
- **Breadcrumb** — full path; click any crumb to jump back.

## Try the full flow

1. **Broker → Complete Files → Push to vendor** on a file → it copies into Shared with Vendor.
2. **Vendor → Client Files Shared with You** → the pushed file appears (filtered to their category).
3. **Vendor → Bids → Upload a bid** → goes privately to broker + admin.
4. **Broker → Bids → Present to client** on a bid → it moves into Bids Presented to Client.
5. **Client → Bids Presented to You** → sees only the presented bid, not the full pool.

## Developer notes

- Self-contained HTML, no dependencies. Seed data in the `TREE` object at the top of the `<script>`.
- Node types: `root → client → year → project`; each project has `folders.{complete, bids}`.
- A complete-file with `sharedWithVendor:true` appears in "Shared with Vendor". A bid with `presented:true` appears in "Bids Presented to Client".
- File model: `{id,name,file,kind,cat,from,isNew,status,sharedWithVendor?,presented?,vtype?,due?,folder}`.
- Project model carries `company`, `renewal` (ISO date), `coverage` — used for display and the sort control.
- Permissions are enforced by which files each role's view queries — replicate server-side.

## Hosting

Push this folder to a GitHub repo → Settings → Pages → deploy from branch. Live at `https://<user>.github.io/<repo>/`. Main file is `index.html`.
