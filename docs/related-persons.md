# Forward and reverse relations

This page explains the reverse-link keys on the `/pika-json/taxonomy/{tid}` endpoint and how to merge them with a term's own (forward) links without duplicates:

- `field_related_person_reverse` on person terms (since 1.2.0), covered first.
- `field_related_place_reverse`, `field_related_organization_reverse` and `field_related_event_reverse` on place, organization and event terms (since 1.3.0), covered in [Places, organizations and events](#places-organizations-and-events).

## Background

A related-person link is entered on one record only. For example, George Wallace Bowman (tid 11422) lists Marion George Bowman (tid 6790) as his child. Marion's own record doesn't link back to George.

Starting with version 1.2.0, the JSON for a `person` term includes `field_related_person_reverse`. It lists `related_person_bundle` paragraphs on **other** taxonomy terms that point at this term. Those terms can be person, event or corporate_body terms. Links from islandora_object nodes are not included yet.

Two facts from the site config shape the data:

- A term has **at most one** `field_related_person_paragraph`.
- That paragraph's `field_related_person` can hold **any number** of people.

## What each field means

The table uses the George → Marion example.

| | On George's record (forward) | On Marion's record (reverse) |
|---|---|---|
| Field | `field_related_person_paragraph` | `field_related_person_reverse` |
| Who owns the paragraph | George (this term) | George (the `host`) |
| `field_related_person[].tid` | Marion, **the other person** | Marion, **this term**, possibly alongside other people |
| The person to link to | `field_related_person.tid` | `host.tid` |
| `relation` describes | the other person as seen from this record: "Marion is my **Child**" | this term as seen from the host: "I am George's **Child**" |

A reverse item holds the same paragraph, seen from the other end. The relation is never flipped for you. On Marion's record, `local:chd` means "Marion is George's child," so George is Marion's **parent**.

### Extra keys on reverse items

Each reverse item has the same shape as a `field_related_person_paragraph` item, plus two keys:

- `host`: the term that owns the paragraph (`tid`, `name`, `vocabulary`, optional `field_thumbnail`). This is the record to link to.
- `linked_forward`: `true` if this term's own paragraph already points at the host.

Example from tid 6790:

```json
"field_related_person_reverse": {
  "id": "72196",
  "type": "related_person_bundle",
  "parent_id": "11422",
  "parent_type": "taxonomy_term",
  "parent_field_name": "field_related_person_paragraph",
  "field_related_person": {
    "tid": "6790",
    "name": "Marion George Bowman",
    "vocabulary": "person",
    "relation": "local:chd",
    "relation_label": "Child (chd)"
  },
  "field_related_person_note": null,
  "host": {
    "tid": "11422",
    "name": "George Wallace Bowman",
    "vocabulary": "person",
    "field_thumbnail": { "url": "...", "mime": "image/jpeg", "filename": "person-11422.jpg" }
  },
  "linked_forward": false
}
```

The key is `null` when nothing references the term.

## Points to watch

1. **Values can be a single object or a list.** The module returns one item as an object and several as an array. Convert every value to a list before you loop over it.
2. **A reverse item's `field_related_person` can name other people too.** The host's one paragraph may list several people. Only use the entries whose `tid` equals the term being viewed. Those entries hold the relation that applies to this term.
3. **`linked_forward: true`** means this term's own paragraph already points at the host. Keep the forward entry and skip the reverse one.

## Merging without duplicates

Key everything on the other person's `tid`. Forward links are added first, so they win.

```php
function asList($v): array {
  if ($v === null) return [];
  return array_is_list($v) ? $v : [$v];
}

$thisTid = (string) $term['tid'];
$related = [];   // keyed by tid of the other person

// 1. Forward: links entered on this record.
foreach (asList($term['field_related_person_paragraph'] ?? null) as $p) {
  foreach (asList($p['field_related_person'] ?? null) as $person) {
    $related[$person['tid']] ??= [
      'tid'            => $person['tid'],
      'name'           => $person['name'],
      'vocabulary'     => $person['vocabulary'],
      'thumbnail'      => $person['field_thumbnail'] ?? null,
      'relation'       => $person['relation'] ?? null,
      'relation_label' => $person['relation_label'] ?? null,
      'note'           => $p['field_related_person_note'] ?? null,
      'direction'      => 'forward',   // relation = what THEY are to me
    ];
  }
}

// 2. Reverse: links entered on other records that point here.
foreach (asList($term['field_related_person_reverse'] ?? null) as $r) {
  $host = $r['host'];
  if (!empty($r['linked_forward']) || isset($related[$host['tid']])) {
    continue;   // already listed from the forward side
  }
  foreach (asList($r['field_related_person'] ?? null) as $person) {
    if ((string) $person['tid'] !== $thisTid) {
      continue;   // entry about someone else on the host's paragraph
    }
    $related[$host['tid']] = [
      'tid'            => $host['tid'],
      'name'           => $host['name'],
      'vocabulary'     => $host['vocabulary'],   // person, event, or corporate_body
      'thumbnail'      => $host['field_thumbnail'] ?? null,
      'relation'       => $person['relation'] ?? null,
      'relation_label' => $person['relation_label'] ?? null,
      'note'           => $r['field_related_person_note'] ?? null,
      'direction'      => 'reverse',  // relation = what I am to THEM
    ];
    break;   // one entry per host
  }
}

$related = array_values($related);
```

The `isset($related[$host['tid']])` check repeats what `linked_forward` already tells you. It stays in so the merge still works if the flag and the forward data ever disagree.

## Labels for reverse links

Because the relation on a reverse link is stored from the host's side, it needs either a flipped label or wording that names the host. Some local relations have clear opposites:

| Stored (host's view) | Label on this record |
|---|---|
| `local:chd` Child | Parent |
| `local:par` Parent | Child |
| `local:emp` Employee | Employer |
| `local:epr` Employer | Employee |
| `local:spo` Spouse, `local:sib` Sibling, `local:ptr` Partner, `local:rel` Related, `local:aka` Also Known As | same label |

Most MARC relators (Author, Photographer and so on) and roles like Founder or President have no natural opposite. For those, word the link from the host's side, for example "Founder of: *Palisade National Bank*". Use "Related to" for anything not mapped.

## Limitation

The merge removes duplicate **people**, not duplicate **relationships**. If Marion's record already lists George with any relation, George's "Child" link is hidden, even when Marion's record says something else, like "Related." To show both relations, merge them into a list on the same entry instead of skipping the reverse one.

## Places, organizations and events

Since 1.3.0, place (`geo_location`), organization (`corporate_body`) and event terms also list the other terms that point at them. These links are not paragraphs. They are typed-relation fields directly on the other term, so the items have a different, flatter shape.

### Which lists appear

| Term vocabulary | Reverse key | Hosts can be |
|---|---|---|
| `geo_location` | `field_related_place_reverse` | person, event, corporate_body, geo_location |
| `corporate_body` | `field_related_organization_reverse` | person, event, corporate_body, library |
| `event` | `field_related_event_reverse` | event |

A key only appears on vocabularies the field can point at. The value is `null` when nothing points at the term. Person terms get none of these keys, because none of the three fields can reference a person. `field_relationships`, the military fields and links from repository items (nodes) are not included.

### Shape

Unlike the person list, these keys are always wrapped, because a popular place can have hundreds of referrers:

```json
"field_related_place_reverse": {
  "total": 800,
  "count": 95,
  "by_vocabulary": {
    "corporate_body": { "total": 40,  "count": 40 },
    "event":          { "total": 5,   "count": 5 },
    "person":         { "total": 755, "count": 50 }
  },
  "items": [
    {
      "host": { "tid": "...", "name": "Aaron Delaney Fletcher", "vocabulary": "person", "field_thumbnail": { "...": "..." } },
      "relation": "local:adr",
      "relation_label": "Address (adr)",
      "linked_forward": false
    }
  ]
}
```

- `items` is always a list, even with one entry. It holds at most **50 hosts per host vocabulary**, grouped by vocabulary (alphabetical), each group sorted by name.
- `total` / `count` are the overall number of referring terms and the number returned in `items`.
- `by_vocabulary` gives `total` and `count` for each host vocabulary that has at least one reference. Use it to show per-type sections with their own "and N more", e.g. "People (50 of 755)", "Organizations (40)".
- `host` is the term to link to. Use `host.vocabulary` to build the right Pika URL.
- `relation` / `relation_label` describe **this term from the host's side**, like the person list. "Address" on a place means "this place is the host's address". If one host links here with more than one relation, both become arrays. If the host's field is untyped, they are `null`.
- `linked_forward` is `true` when this term already links to the host through **any** of its own taxonomy reference fields (`field_related_place`, `field_related_organization`, `field_related_event`, and so on) or its related-person paragraph.

### Merging without duplicates

Same rule as people: forward links win, reverse links fill the gaps, and everything is keyed on the other term's `tid`. Forward links on these vocabularies come from the plain taxonomy fields, which follow the module's single-object-or-list convention.

```php
$related = [];   // keyed by tid of the other term

// 1. Forward: the term's own reference fields.
foreach (['field_related_place', 'field_related_organization', 'field_related_event'] as $field) {
  foreach (asList($term[$field] ?? null) as $ref) {
    $related[$ref['tid']] ??= [
      'tid'            => $ref['tid'],
      'name'           => $ref['name'],
      'vocabulary'     => $ref['vocabulary'],
      'relation'       => $ref['relation'] ?? null,
      'relation_label' => $ref['relation_label'] ?? null,
      'field'          => $field,
      'direction'      => 'forward',   // relation = what THEY are to me
    ];
  }
}

// 2. Reverse: other terms pointing here.
foreach (['field_related_place', 'field_related_organization', 'field_related_event'] as $field) {
  $reverse = $term[$field . '_reverse'] ?? null;
  if ($reverse === null) {
    continue;
  }
  foreach ($reverse['items'] as $r) {
    $host = $r['host'];
    if ($r['linked_forward'] || isset($related[$host['tid']])) {
      continue;   // already listed from the forward side
    }
    $related[$host['tid']] = [
      'tid'            => $host['tid'],
      'name'           => $host['name'],
      'vocabulary'     => $host['vocabulary'],
      'thumbnail'      => $host['field_thumbnail'] ?? null,
      'relation'       => $r['relation'],
      'relation_label' => $r['relation_label'],
      'field'          => $field,
      'direction'      => 'reverse',   // relation = what I am to THEM
    ];
  }
}

$related = array_values($related);
```

`asList()` is the helper defined in the person example above. For person terms, run the person merge first and then this one, into the same `$related` array.

### The cap and `linked_forward`

Only the first 50 hosts by name in each host vocabulary are returned, so the merge can only remove duplicates among them. A forward-linked host that sorts after its vocabulary's first 50 is simply not in `items`, so it can't show up twice. The totals still count it, though, so "and N more" can be slightly high when two-way links exist.

### Labels

Most place and organization relations read naturally from the host's side, so word reverse links that way. For example, on a place: "Address of: *Aaron Delaney Fletcher*". On an organization: "Employer of: …" for `local:emp`, or "Related to" for anything unmapped. The flipped-label table in [Labels for reverse links](#labels-for-reverse-links) applies here too.

### Example tids (local site)

| tid | Term | Shows |
|---|---|---|
| 2006 | Camp Hale, Eagle County (place) | 3 hosts: person, event, organization |
| 1006 | Routt County (place) | `total: 800`, `count: 95`; `by_vocabulary.person` is 755 / 50 |
| 1902 / 2651 | Heiberger School / Vega School (places) | Two-way links, so `linked_forward: true` |
| 18566 | Colorado Mountain College (organization) | Hosts from organizations, libraries, people |
| 3675 | Rose Mall, Cinderella City (organization) | Two-way links with 3863 and 4639 |
| 3508 | World War II (event) | Three events pointing at it |
