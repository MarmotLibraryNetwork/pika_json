# Pika JSON — Release Notes

## v1.4.0 (2026-12-04)

**What's new**

- **Reverse links are now limited per type of record.** The place, organization and event reverse lists return up to 50 entries for *each* type of linking record (people, organizations, events, libraries, places) instead of 50 overall. A county linked from hundreds of people still shows its organizations and events. A new `by_vocabulary` section gives the total and returned count for each type, so Pika can show "50 of 755 people".

**Please note — a change in behavior**

- `count` can now be more than 50, and `items` is grouped by type (alphabetically), then sorted by name within each group.

---

## v1.3.0 (2026-11-30)

**What's new**

- **Reverse links for places, organizations and events.** Place, organization and event records (`/pika-json/taxonomy/{tid}`) now list the other records that point at them through "Related Place", "Related Organization" or "Related Event", for example every person whose address is a given county. Each list shows up to 50 entries plus a total count. Links from repository items are not included yet.

---

## v1.2.0 (2026-10-13)

**What's new**

- **Reverse links between people.** A person's record (`/pika-json/taxonomy/{tid}`) now includes `field_related_person_reverse`, listing other people, events, and organizations whose "related person" entries point at this person, even when this person's record doesn't link back. Each entry identifies the linking record (`host`) and indicates whether this person already links to it (`linked_forward`). Links from repository items are not included yet.

---

## v1.1.0 (2026-05-12)

**What's new**

- **Faster, paginated child listings.** Collections and Compound Objects with many child items (e.g., a large photo collection or multi-page document) can now have their children fetched in pages instead of all at once. A new endpoint, `/pika-json/node/{nid}/children`, returns children 10 at a time by default, with page and page-size controls. This avoids slow, oversized responses for large collections.
- **More complete thumbnail information for subjects/topics.** Taxonomy term thumbnails now include additional details (alt text, title, image dimensions) when available, matching the level of detail already provided for other images.
- **Fixed a data accuracy bug.** Fields that can hold multiple values (for example, a record with several notes or several identifiers) were previously only returning the first value. All values are now returned correctly.

**Please note — a change in behavior**

- Child items are no longer automatically included inside the main record response for Collections and Compound Objects. Any integration that previously read `children` from the `/pika-json/node/{nid}` response needs to switch to the new `/pika-json/node/{nid}/children` endpoint described above.

---

## v1.0.0 (2026-04-24)

Initial release. Provides JSON endpoints for:

- A single repository item and its associated media (`/pika-json/node/{nid}`), including embedded child items for Collections and Compound Objects.
- A single taxonomy term/subject heading (`/pika-json/taxonomy/{tid}`).
