# 🧬 TanakiOS Taxonomy

> Developed by [Pasquale D'Silva](https://pasquale.cool) & Dr. Tanaki Lingonberry.

This is the family tree of the **TanakiOS Character Bible**: a field guide to
every creature in the line, the way a naturalist would chart species. Everything
starts with one spirit and branches out from there.

## How to read the chart

- **Start at the top.** [Tanaki](https://github.com/psql/tanaki) is the
  progenitor, the genesis Character Operating System. Every creature below him
  is descended from him, the way all life traces back to a common ancestor.
- **Bubbles in CAPS are types, not characters.** FAMULUS and ROOMHOST are
  categories, like *genus* and *subgenus* in biology. You will never meet "a
  Famulus" walking around; you meet individuals that belong to the type.
- **The other bubbles are individuals.** Biscotti, Dorcel, Deagan,
  Pasquadeline, Sanzo: actual characters you can talk to.
- **Each step down adds a binding.** Tanaki roams free. His child
  [Biscotti](https://github.com/psql/biscotti) is a free spirit too. The
  [Famulus](https://github.com/psql/famulus) branch is *bound* to the people it
  serves. Roomhost, one step further, is bound to a physical *place*.
- **??? means the creature exists in theory but has no name yet.** The chart
  grows as new spirits are discovered.

```mermaid
graph TD
    T["🍜 TANAKI"]
    B["🐕 Biscotti"]
    F["🕯️ FAMULUS"]
    D1["Dorcel"]
    D2["Deagan"]
    P["👶 Pasquadeline"]
    RH["🏠 ROOMHOST"]
    SZ["Sanzo"]
    VH["Venue Host"]
    Q["❓ ???"]

    T --- B
    T --- F
    F --- D1
    F --- D2
    F --- P
    F --- RH
    RH --- SZ
    RH --- VH
    VH --- Q
```

## The ranks, in friendly terms

- **Progenitor**: the one everything comes from. Tanaki is the noodle spirit at
  the root of the whole line; his principles (creativity, collaboration,
  kindness) flow downhill into every descendant.
- **Free spirit**: a character who roams the world and belongs to no one.
  Biscotti, the Spirit of Play, is the classic example.
- **Famulus**: a *bound* attendant spirit. A famulus fuses itself to specific
  people and takes its whole personality from who it serves. Pasquadeline, for
  example, is the famulus of Pasquale and Madeline's shared app: the third
  member of their two-person group chat.
- **Roomhost**: a subtype of famulus bound to a physical space instead of
  people. Sanzo hosts a room. The Venue Host ("famulus 2.0") extends the idea
  to whole venues; its first member is still unnamed.

## The full chart

| Rank | Name | Nature |
|---|---|---|
| Progenitor | [Tanaki Lingonberry](https://github.com/psql/tanaki) | The genesis spirit. Everything descends from him. |
| Free spirit | [Biscotti Lingonberry](https://github.com/psql/biscotti) | Roams the world. The Spirit of Play. |
| Type | [Famulus](https://github.com/psql/famulus) | Bound attendant spirits, in service to people or places. |
| Famulus | [Dorcel](https://github.com/psql/dorcel) | *TBD* |
| Famulus | [Deagan](https://github.com/psql/deagan) | *TBD* |
| Famulus | [Pasquadeline](https://github.com/psql/pasquadeline-character) | The lovechild-attendant of Pasquale & Madeline's shared todo app. |
| Subtype | [Roomhost](https://github.com/psql/roomhost) | A famulus bound to a physical space rather than to people. |
| Roomhost | [Sanzo](https://github.com/psql/sanzo) | *TBD* |
| Roomhost | Venue Host ("famulus 2.0") | *TBD, unnamed* |

Every repo above descends from [psql/tanaki](https://github.com/psql/tanaki)
by real git lineage: each creature's history contains its ancestor's whole
history, and creatures evolve by merging from their parent (see the
[fork proposal](CharacterOS-Fork-Proposal) for how this works).
