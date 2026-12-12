# Core Domain Distillation - Tiferet Knowledge Base

**Status:** Draft - **Domain:** Knowledge Base
**Companion:** docs/domain-vision.md

## 1. Purpose of this document

The vision statement says what the Knowledge Base is for. This document says how the domain works: its vocabulary, its behaviors, the rules those behaviors keep, and how the parts relate to each other. It is written for the people who know the domain: writers, editors, researchers, and the experts who design how a team keeps its knowledge. Read it before you propose a change to how documents, sections, or search behave.

Sections of this document are numbered so that other documents can cite a specific claim by its number. This document never cites those other documents back.

Some parts of the domain are settled in practice and some are not. Parts marked **intended** describe how the domain should work, as agreed in analysis, and are not yet fully in place. Everything else describes the domain as it works today.

## 2. The core domain, restated precisely

The core domain of the Knowledge Base is **the keeping of structured writing so that it can be shaped, related, and found**.

It has one shape:

> **Write** - **Organize** - **Relate** - **Find**

A document is written as an outline of sections. It is organized by where it lives, what kind it is, and what it is about. It is related to other documents by stated relationships. It is found again through its place, its labels, its words, or its meaning. Throughout, the section is the unit that carries history, notes, order, and search results.

The domain has four axes of variation:

1. **Shape of the document** - a flat run of sections, or an outline with subsections up to three levels deep. The rules that keep an outline sound are the same for every document.
2. **Vocabulary of the team** - the folders, categories, tags, templates, and named values a team chooses. The domain provides the kinds of label. The team provides the labels.
3. **Lens of finding** - by words, by meaning, or by both together, narrowed by place or by kind.
4. **Form of exchange** - the writing format used to bring a document in or send it out. Today that is plain heading-based text.

Everything else, such as the ordering of sections, the keeping of history, the attaching of notes, and the stating of relationships, is the same job whatever the shape, vocabulary, lens, or form.

## 3. Ubiquitous language

**Knowledge Base** - this domain, and one collection of documents together with everything that organizes them.

**Document** - a titled piece of writing made of ordered sections. A document is the unit that is placed, classified, labeled, related, and retired.

**Section** - a titled part of a document, and the unit of knowledge. A section has a heading, a kind of content, an icon if the author wants one, a place in the document's order, its passages, its history, and its notes.

**Subsection** - a section that sits under another section. **Intended:** a section may have a parent section, so that a document is an outline and not only a list.

**Outline** - the arrangement of a document's sections as parents and children, read in document order.

**Depth** - how many levels down a section sits. A section with no parent is at depth 1. A subsection is one deeper than its parent. The deepest allowed depth is 3. **Intended.**

**Section number** - the position of a section in the outline, written as ordinals joined by points, such as 1, 1.1, 1.1.1, and 1.2. It is not kept on the section. It is worked out from the outline when a document is compiled for export and numbered output is asked for, and it is never typed in by hand. **Intended.**

**Levels of elaboration** - the progressive zoom writers give to depths 1, 2, and 3 in structured writing: depth 1 states the topic's purpose and outward conditions (overview), depth 2 states the governing rules and how conditions change (behavior), and depth 3 gives the full working detail needed to act on it (particulars). The Knowledge Base holds the three depths and does not require this reading. **Intended.**

**Passage** - a block of a section's writing: ordinary text, a quotation, a code sample, or a list item.

**Run** - a stretch of text inside a passage that shares one style: plain, bold, italic, struck through, code, or a link with a web address.

**Content kind** - how a section's writing is treated: as formatted text, as plain text, or as code.

**Revision** - a numbered snapshot of a section's earlier heading, content kind, and passages, taken when the section is rewritten. Revision numbers are never reused.

**Note** - a short plain-text comment, with an author's name, left beside a section. A note may reply to another note. A note is not part of the section's writing.

**Folder** - a named place that holds documents and other folders. A document has at most one folder. Folders nest, and a folder is never placed inside itself or inside one of its own descendants.

**Category** - the one kind a document belongs to, such as meeting notes or design documents. A category has a name, an optional description, an icon, and a color.

**Tag** - a shared label a document can carry along with any number of others. A tag has a name and an optional color. A tag does not replace the category.

**Named value** - a fact recorded on a document under a chosen name, with one value that is text, a number, or a yes or no. Each name has one value on a document.

**Template** - a reusable outline of section blueprints, with default headings, content kinds, and starting text, from which new documents are begun. A template may suggest a category.

**Status** - where a document is in its life: draft, published, or archived. New documents are drafts.

**Access label** - the word public, private, or restricted on a document or a folder, with an optional named owner. An absent label reads as public.

**Link** - a directional relationship from one document to another. It says that the first document references, supersedes, or is related to the second.

**Search** - finding sections, not whole documents, and ranking them.

**Keyword match** - ranking sections by how well the words of a section agree with the words of a question.

**Meaning match** - ranking sections by how close their meaning is to the meaning of a question.

**Meaning profile** - a compact summary of what a section means, supplied from outside the Knowledge Base, used by meaning match.

**Potentially out of sync** - the mark a meaning profile carries when the section it covers has been updated since the profile was supplied. **Intended.**

**Combined match** - one ranking made by merging the keyword ranking and the meaning ranking.

**Import** and **export** - bringing a document in from, and sending it out as, plain heading-based text.

## 4. What the domain reads and operates on

**The writing.** Authors write documents the way they already do: headings, paragraphs, lists, quotations, code samples, emphasis, and links. The domain reads this writing as an outline of sections made of passages made of runs, and it never needs the author to describe the structure separately.

**The vocabulary.** The team's folders, categories, tags, templates, and named values are read as the shared vocabulary against which every document is placed and described. Every reference to one of these must name something that exists.

**The questions.** A search question is some words, or a meaning profile for the question, or both. A question may be narrowed to one folder, one category, or one document.

**The conventions that give the domain its leverage.** A document begins with a title heading. Its sections follow in an order that reads as an outline. A section's depth comes from its place in the outline. A section's number comes from its depth and order, and appears only when a compiled, numbered export asks for it. A team's vocabulary is stated once and reused.

## 5. The behaviors

### 5.1 Documents: creating, describing, and retiring

*Bringing a document into being, and keeping its description true.*

A document is created with a title and, if wanted, a category, a folder, a template it came from, and an access label with an owner. It begins as a draft and can be published or archived. Its title, status, category, and folder can be changed. Setting an access label always restates the label, and an owner that is omitted or blank clears the owner. Removing a document removes everything attached to it: its sections with their revisions, notes, and meaning profiles, its named values, and every link that starts or ends at it.

**Agnostic or variable:** agnostic. Works the same for every shape, vocabulary, lens, and form. A document's category, folder, and template are drawn from the team's vocabulary, and the document must name only things that exist.

### 5.2 Sections: writing, ordering, and removing

*Building and reshaping the body of a document.*

A section is added with a heading and a content kind, and takes the next place in the document or a place the author chooses. Its writing can be rewritten. The order of sections can be rearranged, and a rearrangement is accepted only if it still reads as a sound outline. A section can be removed. A rewrite that changes nothing leaves no new revision. **Intended:** a section may be given a parent, a section with subsections can be moved to another parent along with everything under it, and removing a section removes all of its subsections, because they are tied to it in meaning.

**Agnostic or variable:** agnostic. The only thing that varies is the content kind, which changes how the writing is read, not how the section behaves.

### 5.3 Outlines: depth, numbering, and soundness

*Keeping a document's sections readable as an outline.* **Intended.**

A document's outline is sound when every section's parent exists and is not the section itself, no chain of parents loops back, no section is deeper than 3, every parent comes before its children, and the descendants of a section follow it without a section from elsewhere in between. Depth is worked out from the outline each time it is needed. Section numbers are not kept on the section either. They are worked out from the outline when a document is compiled for export and numbered output is asked for. Neither is kept as a separate fact that could disagree with the outline. When a section moves, its number follows its new place in the outline. Moving a section is expected to be rare, because it usually signals a conceptual misalignment being put right. How a section is presented by heading level is also a matter for compilation and export, and is not kept on the section. A document in which no section has a parent is a flat list, and its numbers are simply 1, 2, 3 in order.

**Agnostic or variable:** agnostic. It is the same for every document, and a flat document is the simplest case of the same rules.

### 5.4 History: revisions

*Making sure no rewrite is final.*

Every time a section's writing is rewritten, the passages being replaced are first kept as a numbered revision. Revisions can be listed, and any one can be put back. Putting one back keeps the current writing as a new revision first, so a restore can itself be undone. A restore returns the writing only. The heading and the content kind stay as they are.

**Agnostic or variable:** agnostic.

### 5.5 Notes

*Letting readers respond to a section without changing it.*

A note is added to a section with an author's name and plain text. A note can reply to another note. Notes are listed for a section. A note that has replies cannot be removed until the replies are gone. When a section or a document is removed, its notes go with it. Notes are not part of the writing, so rewriting a section does not erase them and sending a section out does not include them.

**Agnostic or variable:** agnostic.

### 5.6 Organization: folders, categories, tags, named values, and templates

*Giving documents a home, a kind, subjects, and facts.*

Folders are created, nested, and moved. A folder cannot be moved into itself or into its own descendants. A document can be moved into a folder or taken out of any folder. Removing a folder does not remove its documents. They simply no longer have a folder. A category cannot be removed while any document still belongs to it. A tag cannot be removed while any document still carries it. A tag is applied to and taken off a document independently of its category. A named value is set on a document with an explicit kind of value and is checked against that kind. A number is not a yes or no, text is never turned into a number, and a document's own header facts, such as its title or status, are not named values.

A template is created with its section blueprints and can be changed or removed. Applying a template begins a new document with the template's sections stamped into it. After that the document is independent of the template, and later changes to the template do not touch it. **Intended:** by default, a document's access privileges are kept consistent with those of the folder it sits in. More specific access privileges, based on a user or a role, may be added later, and for the time being they are the only planned exception to that default. **Intended:** template blueprints may themselves be outlines.

**Agnostic or variable:** variable along the vocabulary axis. The behaviors are the same for every team. The folders, categories, tags, templates, and named values differ for each Knowledge Base.

### 5.7 Relationships: links between documents

*Stating how one document stands to another.*

A link has a source document, a target document, and one of three relationships: references, supersedes, or is related to. Links are directional, and adding a link in one direction does not add the reverse. Links can be added, removed, and listed for a document. A link must name two documents that exist and must use one of the three relationships.

**Agnostic or variable:** agnostic. The three relationships are fixed by the domain.

### 5.8 Finding: keyword, meaning, and combined search

*Locating the sections that answer a question.*

Keyword match ranks sections by how well their words agree with the words of a question. The same word splitting is applied to the section and to the question, upper and lower case are treated alike, and punctuation separates words. A repeated word in a question adds nothing, and the order of the words does not change the score.

Meaning match ranks sections by how close their meaning profile is to the meaning profile of the question. Only sections that have a profile can be found this way. A section loses its profile when it is removed. **Intended:** when a section is updated, its meaning profile is not regenerated automatically, because there is no dependable way to do so. Instead, the profile is flagged as potentially out of sync with the writing it covers, so that whoever supplied it can refresh it.

Combined match merges the two rankings. A section's combined score rewards being near the top of either ranking, and more so of both. Equal scores are ordered the same way every time, so the same question gives the same answer. The result is cut to the length the reader asks for, after merging, and a limit below one gives an empty result and not an error.

Every kind of search can be narrowed to a folder, a category, or one document. Narrowing decides which sections take part, and does not change their scores. A blank question matches no words but is still a valid question, so a combined search with a blank question still uses its meaning side. Documents can also be listed by folder, category, status, tag, named value, and access label.

**Agnostic or variable:** variable along the lens axis. The three lenses differ. The narrowing and the ordering rules are the same.

### 5.9 Exchange: importing and exporting

*Letting writing move in and out.*

Import brings in a document written as plain heading-based text. The first heading is the title, and the sections that follow become the document's sections, with the document's category, folder, and template optionally set. Export sends a document out as the same kind of text, with its sections in order. **Intended:** import reads headings of three levels as an outline, and does not mistake a heading-like line inside a code sample for a real heading. Export writes each section at the heading level that matches its depth, with section numbers if the reader asks for them. Heading levels and section numbers in an export are worked out during compilation from the outline, not read from each section. When a section has moved, the number it is given in the next export follows its new place. Notes are never part of an export.

**Agnostic or variable:** variable along the form axis. Plain heading-based text is the form today. The meaning of the exchange, that a document comes in whole and goes out whole, does not depend on the form.

## 6. How the behaviors compose

The behaviors form one path from writing to finding, with history and notes alongside:

```mermaid
flowchart LR
    W[Write a document] --> S[Shape its sections]
    S --> O[Organize it]
    O --> R[Relate it]
    R --> F[Find it]
    S --> H[Keep history]
    S --> N[Leave notes]
    I[Import] --> W
    S --> X[Export]
```

- **Write and shape.** A document is created, its sections are written, and its outline is kept sound. Each rewrite keeps a revision.
- **Organize.** The document is given a home, a kind, subjects, facts, and, if it started from a template, that origin.
- **Relate.** The document is linked to the documents it references, supersedes, or sits beside.
- **Find.** The sections of every document are open to keyword, meaning, and combined search, narrowed by place or kind.
- **Alongside.** History and notes attach to sections throughout, and import and export are the doorways in and out.

Two compositions matter most. Applying a template composes the template's vocabulary with document creation: the template's sections are stamped into a new document and the link back to the template is broken. A combined search composes two independent rankings into one, and either ranking may be empty without spoiling the other.

## 7. Relationships and cross-boundary rules

### 7.1 Containment

A Knowledge Base holds documents. A document holds sections. A section holds passages, and a passage holds runs. **Intended:** a section may hold subsections. A document sits in at most one folder and has at most one category, and it may carry any number of tags and named values.

### 7.2 What attaches to a section

Revisions, notes, order, depth, meaning profile, and search standing all attach to the section. A section number does not: it is worked out from the outline at compilation, when export asks for numbered output. This is deliberate. Whatever is true for a section at depth 1 is true at depth 3.

### 7.3 Rules that keep references honest

- A document may name a folder, category, or template only if it exists.
- A category or a tag in use cannot be removed. A folder in use can be removed, and its documents become unfiled.
- A link, a tag application, and a note must name things that exist.
- A folder is never its own ancestor.
- A section's outline position must satisfy the soundness rules in 5.3. **Intended.**

### 7.4 What does not cross a boundary

The access label and the owner are recorded here and enforced elsewhere. **Intended:** by default, a document's access privileges stay consistent with those of its parent folder. Keeping them consistent is this domain's concern, while deciding what the privileges allow for a given person stays outside it. The meaning profile is produced elsewhere and held here. An author's name on a note is whatever the surrounding application supplies, and is not an account.

## 8. The agnostic core and the variable edge

### 8.1 Built once

- The section as the unit of knowledge, with its order, passages, history, notes, and search standing.
- The soundness rules for an outline, and the derivation of depth and numbers from it. **Intended.**
- The keeping and restoring of revisions.
- The rules that keep references honest.
- The ranking rules: how a question is split into words, how the two rankings are merged, how ties are broken, and how a result is cut.

### 8.2 Varies per Knowledge Base

- The team's folders, categories, tags, templates, and named values.
- Which documents are published, archived, public, private, or restricted.
- The writing format used for exchange.
- The source of meaning profiles.
- Whether documents are flat or deeply outlined.

### 8.3 Entanglements, honestly stated

- **A heading level that does nothing.** Sections carry a heading level label that nothing reads. Once depth is derived from the outline, this legacy label is slated for retirement, because how a section is presented by heading level belongs to document compilation and export, not to anything kept on the section.
- **Flattening on a round trip.** Today import treats only top-level headings as sections and treats deeper headings as ordinary text, and export writes every section as a top-level heading. A document with real structure loses it on the way through.
- **Headings inside code samples.** Import today can mistake a heading-like line inside a code sample for a real heading.
- **Three ways to label.** A category, a tag, and a named value all describe a document. The boundaries are drawn by rule: one category, many tags, and named values for facts with a name and a value. The rules are sound, but the temptation to use one in place of another is constant, and the distinction is documented only here.
- **Labels without meaning.** The access label and the owner are recorded but nothing in the domain decides what they permit. A restricted document is restricted by convention until the surrounding application says what that means.
- **Meaning profiles with no known age.** Today a meaning profile is kept when it is supplied and removed when its section is removed, and nothing shows that its section has since been rewritten. **Intended:** a section update does not regenerate its profile, and instead flags the profile as potentially out of sync with the writing it covers (5.8).
- **Search that cannot see everything.** Meaning match only sees sections that have a profile, so a freshly written section is invisible to it until a profile arrives, while keyword match sees it at once.
- **Fixed lists.** The content kinds, the document statuses, the access labels, and the link relationships are fixed lists. A team that needs another has no way to add one.
- **Folders and visibility.** A folder carries its own access label, and today nothing keeps the labels of the documents inside it in step with it. **Intended:** by default, a document's access privileges are kept consistent with those of its parent folder. The only planned exception, for the time being, is more specific access privileges based on a user or a role, which may be added later (5.6).

## 9. Boundaries

### 9.1 Inside the domain

- Documents, sections, and, **intended**, subsections and their outline.
- Passages and runs of rich text.
- Revisions and notes.
- Folders, categories, tags, named values, and templates.
- Links between documents.
- Keyword, meaning, and combined search, and the ordering of results.
- Import and export of whole documents.
- Access labels and owners, as recorded facts.

### 9.2 Outside the domain

- **Deciding who may see what** - owned by the application that uses the Knowledge Base.
- **Accounts, sign-in, and author identity** - owned by the application that uses the Knowledge Base.
- **Producing meaning profiles** - owned by whatever language-understanding capability the application supplies.
- **Showing and editing documents on screen** - owned by the application that uses the Knowledge Base.
- **Publishing to an audience** - owned by the application that uses the Knowledge Base.
- **Where and how knowledge is physically kept** - owned by the platform the Knowledge Base runs on.

## 10. Where this leads

Each item is a direction the analysis implies and is a candidate for its own proposal.

1. **Outlined documents** - sections with parents, a depth limit of 3, a sound-outline rule, and removal and moving of whole subtrees (5.2 and 5.3).
2. **Faithful exchange of outlines** - import and export that keep depth in both directions, with heading levels and optional section numbers worked out during compilation, and that respect code samples (5.9).
3. **Outlined templates** - blueprints that carry their own subsections (5.6).
4. **Out-of-sync flagging on section updates** - flag a section's meaning profile as potentially out of sync whenever the section is updated, without regenerating it automatically (5.8 and 8.3).
5. **Folder-consistent access privileges** - keep a document's access privileges consistent with its parent folder by default, and leave room for the only planned exception for the time being, later user-based or role-based privileges (5.6, 7.4, and 8.3).
6. **Retiring the legacy heading level label** - once depth is derived from the outline, since export presentation works out heading levels from outline depth during compilation (5.3, 5.9, and 8.3).
