# Domain Vision Statement - Tiferet Knowledge Base

**Status:** Draft - **Domain:** Knowledge Base
**Companion:** docs/core-domain-distillation.md

## The bet: knowledge kept as structured writing, not as a pile of pages

Most teams keep what they know in documents, and most document tools treat a document as a single block of text. That works until the knowledge has to be found, trusted, reorganized, or reused. A long specification has structure inside it, but the tool sees one page. A decision is replaced by a newer one, but nothing says so. A passage is rewritten and the earlier wording is gone. A question is asked in different words than the page used, and the search finds nothing.

The Knowledge Base takes the opposite bet. A document is an outline of sections, and each section is a unit the tool understands: it has a place, a history, notes beside it, and a way to be found. Documents are organized by where they live, what kind they are, and what they are about. They are related to one another by stated relationships, not by memory. The writing stays readable by people, and the structure stays available to tools.

## What this domain makes real

**The Knowledge Base is a place where documents live, are shaped, are related, and are found.** It holds documents made of ordered sections, which may themselves contain subsections up to three levels deep. It organizes documents into folders, classifies them with categories and tags, describes them with named values, and starts new ones from templates. It keeps every earlier wording of a section, lets readers leave notes beside a section, records how one document cites or replaces another, and finds sections by their words, by their meaning, or by both together. It brings writing in from, and sends it out to, the plain heading-based text that authors already use.

## What we get for it

### Knowledge that can be found

A reader can search by the words a section uses, or by what it means, or by both together, and can narrow the search to a folder, a category, or a single document. Someone who does not remember the original phrasing still finds the section.

### Writing that keeps its structure

A document with parts, subsections, and detail keeps all of that, with the numbering a reader expects, instead of being flattened to one level. Long, layered writing, such as a specification, lives in the Knowledge Base as it was written.

### Nothing lost by editing

Every rewrite of a section keeps the earlier wording, and any earlier wording can be put back. Notes from reviewers sit beside the section, and rewriting the section does not erase them.

### Documents that know about each other

A document can cite, replace, or sit beside another. The reader sees what a document builds on and what has superseded it, so old decisions are not mistaken for current ones.

### Organization that fits the team

Folders give a document one home. A category gives it one kind. Tags give it any number of subjects. Named values record facts such as an owner, a quarter, or a count. Templates give each new document the shape the team agreed on. A team organizes its knowledge in its own terms, and the Knowledge Base holds that vocabulary consistently.

### Writing that moves freely

A document can be brought in from the plain heading-based text people already write, and sent back out in the same form, so the Knowledge Base never becomes a place where writing is trapped.

## The core of the work

Everything the Knowledge Base does follows one path:

> **Write** a document as an outline of sections -> **organize and relate** it among the other documents -> **find** it again, by place, by label, by words, or by meaning.

One idea holds the rest together: the section is the unit of knowledge. History, notes, search results, and ordering all attach to a section, so what is true for one section is true for every section at every depth. What varies from team to team is the vocabulary around the sections: the folders, categories, tags, templates, and named values. What varies from reader to reader is the lens used to find them. The outline itself is built once and works the same way everywhere.

## What it deliberately does not do

It does not decide who may see a document. A document can carry an access label and a named owner, but what those labels mean for a given person belongs to the application that uses the Knowledge Base. It does not understand language: the meaning-based side of search relies on a summary of each section's meaning that is supplied from outside. It does not present or edit documents on screen, publish them to readers, or hold accounts. Its job is to keep knowledge well structured, well related, and findable, and to do that job reliably for everything built on top of it.
