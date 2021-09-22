# General guidelines

## Data flow

The following diagram introduces the flow of content from sources provided or edited by the researchers to their internal representation in the project database and their public display on the web site. The flow, as indicated by the arrows, goes upward. The **sources** are highlighted in blue and given a unique number (e.g. S1 is for exon_master & exon_reference_system tables in the MS Access database). The import/propagation methods are highlighted in green next to the relevant arrows. The diagram is organised as a stack of layers associated to the location of the content. Each layer is labelled on the left (highlighted in grey): bottom layers are external sources, middle layers are the internal database and the top layers are public web outputs.

![Exon data flow diagram](https://raw.githubusercontent.com/kingsdigitallab/exon/main/doc/images/exon-data-flow.svg)

All the blocks in the diagram deal with foliation or entry numbers. Any change to a folio or entry number will therefore need to be manually updated by the researchers in all the sources so they remain consistent across the system. 

Note that this flow is what we used during the development of the project and up to 2018. It is thus tested and the recommended way to go about changing the content. However it also implies that changes must be done on copies of the Sources as they were the last time they were imported into the system. For instance if an entry number must be changed in the Latin text, this has to be done in the last copy of the MS Word document that was imported a few years ago. If the sources contain other changes they will also be imported and become public. If other changes are breaking the agreed structure (e.g. MS Access databases with missing column, different name or format for the content) or introducing new type of content (e.g. MS Word documents with new types of abbreviations, special characters or constructs, ...) this may also break essential features of the online resource. Testing & adapting the system to cope with such changes requires a lot of effort and is beyond the scope of this final minor editorial work. 

As an alternative, it is possible, for some sources, to export them into a CSV format from the project database and reimport an edited version of that. This technically impossible for the Latin text and not recommended in general for some sources like the MS Access database as it is untested and will breaks the principle of ground truth of the content hosted externally. So far the ground truth for the texts and metadata have been held in by partners rather than being hostage of the resource. The main exceptions are the image annotations and the Codicological & Hand descriptions which were directly edited using the backend environment of the online framework.

## Process

Suggested process:
1. research team edit the content in the internal and external sources as shown in the diagram and make sure that a) the content doesn't introduce format, structural or notational novelties b) the reference system (quire, folio & entry numbers) are consistent across all those sources.
2. KDL will import the external sources and propagate them on the staging site.
3. KDL & partners to review the content.
4. In case of problem, the changes may need to be reverted and their scope reduced to smaller but more stable set of changes. Then return to step 1.
5. After acceptance, KDL will publish the content to the live site and require further testing & review.

# Particular guidelines

...

# Bugs

## Descriptions

1. If one wishes to search by scribe and TIC the Fiefs results show up, but not the FH. E.g eta + Walter de Claville 5 entries appear, but the Fief Holder entry for Eta + Walter, 62a1, constitutes a 6th which does not appear in the first search. 
2. Trying to scroll between 68r and 68v (whether forward or backward), one is instead taken back to 1r.
3. At present, the three ‘cover’ images appear between 49v and 50r. 
4. There is a locus ’template’ which appears if one goes to the very last folio and then clicks on ’next': I’m not sure where this comes from but it needs to be removed. 

## Fixes

1. Cause: the row for entry 62a1 in the master table (S1) is missing a value for the tic1086 column. Resolution: partners to pass updated copy of S1 to KDL for upload & propagation.
2. Manually fixed on staging. (Caused by a line break within 62a1 markup of the Codicological description).
3. Fixed in the code and deployed to staging. (Cause: special order inherited from MoA project. Resolution: corrected so images starting with 'Cover' will always appear before any other folio in the text viewer).
4. Fixed in the code and deployed to staging. (Cause: template is a special page in the codicological description used to create new pages with default content. Resolution: public users (i.e. not logged in) will no longer see 'template' in the text viewer).
