# General guidelines

...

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
