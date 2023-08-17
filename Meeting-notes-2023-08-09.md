Present:
- @bergos (Thomas Bergwinkl)
- @HolgerKnublauch
- @edmondchuc (Edmond Chuc)
- @chasm (Charles Munat)
- @tfrancart (Thomas Francart)
- @berezovskyi (Andrew Berezovskyi)

Agenda:
- Issues
  - Close
    - Timeline Scope #6
    - Subgroups #7
    - Participation #8
    - How we work #9
  - Structuring the SHACL-UI specs #3
    - Use https://speced.github.io/bikeshed/ ?
    - Agree on trying bikeshed
    - @bergos will create the initial document
  - Copy DASH content to the new ontology #12
    - editors/viewers will be copied
    - @bergos creates an initial .ttl file
    - @HolgerKnublauch will add the editors/viewers properties and classes
    - @HolgerKnublauch will add the widgets
    - The final namespace will be defined once the document is filled and we have a better idea of which name fits
  - Declarative & programmatic layout/style #14
    - Discussion about higher level properties monospace vs. isCode vs. media-type
      - Idea: Add additional characteristics on property shape to indicate the media-type (while the datatype would remain xsd:string), and then the widget algorithm would pick up an appropriate widget based on the media-type
  - Use cases
    - We collect use cases in issues and later turn them into PRs

Actions:
- @bergos will close the issues
- @bergos will create the initial spec document
- @chasm happy to help clean up documentation
- @bergos will create the initial namespace .ttl file