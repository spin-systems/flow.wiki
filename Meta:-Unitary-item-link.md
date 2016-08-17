## Motivation

- Relates to: _[[Unitary model of attention]]_
    - ...What if this page were a redirect kept in sync through static analysis?
    - The actual page can be found below, as proof of principle until it's implemented:
      - [copermut `::` Unitary model of attention](https://github.com/lmmx/copermut/wiki/Unitary-model-of-attention)
    - Note: implemented through [[webhooks]] (see [optics : : optic flow](https://github.com/spin-systems/optics/wiki/Optic-flow) notes)
      - Here is an example of why it's important to specify outward links in text to retain knowledge of movement through the links
        - While it would be OK to follow a bad link and create a local copy, it would likely mean you were duplicating prior work and losing its links

## Intra-repo

If `A` and `B` in same domain [i.e. repo/Wiki], simply written as

`A:` See: [[B]]  
`B:` Background: [[A]]

## Same organisation/user

If `A` is in `flow` but `B` is in `optics` (both under `spin-systems` organisation):

`A:` See: [optics : : B](https://github.com/spin-systems/optics/wiki/B)  
`B:` Background: [flow : : A](https://github.com/spin-systems/flow/wiki/A)

- Note lack of visual verification (red link) because Wiki is split across repos now...
  - No longer a single body of thought?

## Different org/user

If `A` is in `spin-systems/flow` but `B` is in `queck/queck.github.io`:

`A:` See: [queck : : B](https://github.com/queck/queck.github.io/wiki/B)  
`B:` Background: [spin-systems/flow : : A](https://github.com/spin-systems/flow/wiki/A)