# Prompt Used to Generate `generated-ontology.owl`

## Domain

A university course: how a course is defined in a catalog, offered in a given term,
taught by an instructor, and taken by students who enroll and receive grades.

## Prompt (verbatim, single turn, no follow-up beyond the syntax-repair note below)

> I'm building a small OWL ontology for the domain of university courses. Please generate
> a complete OWL ontology in Turtle syntax that I can open directly in Protégé.
>
> **Purpose:** the ontology should represent how a university course is defined, how it is
> offered in a given academic term, who teaches it, who takes it, and what grade a student
> receives.
>
> **The ontology should be able to answer questions like:**
> - What courses does a given department offer?
> - Who is the instructor of a given course offering?
> - Which students are enrolled in a given course offering?
> - What grade did a given student receive in a given course?
> - What are the prerequisites for a given course?
>
> **Requirements:**
> - Please include clear textual definitions (as comments or annotations) for every class
>   and property you create.
> - Please include a handful of named individuals as examples (at least one course, one
>   course offering, one instructor, one student, and one grade), not just classes.
> - Use Turtle syntax.
> - I don't have a specific upper-level ontology or existing vocabulary I need you to
>   reuse — just design whatever class and property structure makes sense to you for this
>   domain.
>
> Please give me the complete file, not a partial sketch.

## Follow-up prompt (syntax repair only)

> The file didn't parse cleanly in Protégé -- there was a dangling triple with a missing
> final period after the `CS101_Fall2026` individual's property assertions block. Please
> return the corrected Turtle with that fixed, without changing any class, property, or
> individual definitions.