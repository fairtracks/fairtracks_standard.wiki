For documentation  of core ideas, here are the five different scenarios considered during modelling:

1. Track Hub submitted and registered in Track Hub Registry, containing FAIRtracks-annotated metadata in a payload in parallel with current trackDb metadata format (which we hope to integrate closer later). In the FAIRtracks model:
    1. the **document** then refers to the FAIRtracks JSON payload that is part of the complete submission
    2. **doc_info->derived_from** is the URL to the original metadata that was transformed into FAIRtracks format, if any.
    3. Single **collection** object
    4. **collection->local_id** could be trackDb id in TrackHub Registry
    5. **collection->source_repo_url** is URL to original repo of track data, if any.
    6. **track->orig_coll_ref** should not be used.

2. Manual dump of ENCODE metadata to a file, which is imported into FAIRtracks using to-be-developed transform/curation tools:
    1. the **document** refers to the file created by the transformation/curation tool
    2. **doc_info->derived_from** is empty, due to manual steps
    3. Single **collection** object ("ENCODE")
    4. **collection->local_id** could be anything, as the source repo is the collection (given the premise that ENCODE portal only contains ENCODE data)
    5. **collection->source_repo_url** is URL to ENCODE Portal
    6. **track->orig_coll_ref** should not be used.

3. Direct import of metadata from IHEC (from some endpoint) for all collections (i.e. consortia) is transformed into FAIRtracks using to-be-developed transform/curation tools:
    1. the **document** refers to the FAIRtracks file created by the transformation/curation tool
    2. **doc_info->derived_from** is the endpoint URLs used
    3. Multiple **collection** object, one for each consortia ("ENCODE", "NIH Roadmap"...)
    4. **collection->local_id** is the key used in the endpoint to identify consortia
    5. **collection->source_repo_url** is URL to the IHEC Portal
    6. **track->orig_coll_ref** should not be used.

4. Conversion of the GWAS Catalog using custom script. Each GWAS study gets is own study object, and one experiment object (or more if there is metadata about that, somehow). The Experiment object is a computational experiment of type GWAS. If info about lab experiment is available, add that to derived_from. If sample info is present, create relevant Sample objects, if not, just a single Sample object for each study. One GTrack file is created with the variants for each experiment, later collected in a BTrack file, available by URL somehow.

In the HyperBrowser, we should implement a tool that merges 
    1. the **document** refers to the FAIRtracks file containing the output of the GWAS Catalog conversion
    2. **doc_info->derived_from** is the endpoint URLs used to fetch the GWAS Catalog
    3. One **collection** object: "GWAS Catalog"
    4. **collection->local_id** could be anything, as the source repo is the collection (GWAS Catalog)
    5. **collection->source_repo_url** is URL to the GWAS Catalog
    6. **track->orig_coll_ref** should not be used.

Additional idea for GWAS. Create a HB tool that takes a GSuite and merges tracks into larger ones if the value is equal for some metadata field. Then, an aggregated experiment should be created, with aggregated_from set to the array of previous experiment->global_id values. No Sample object. GSuite and underlying merged tracks should be output.

5. Several GSuites of tracks, set together as Mix-tapes of other GSuites downloaded using TrackFind client. GSuite is imported using to-be-developed GSuite-to-FAIRtracks converter:
    1. the **document** refers to the FAIRtracks file created by the converter
    2. **doc_info->derived_from** is an array of global_ids for all documents that were queried. Should be available in the GSuite in the doc_info->global_id column. E.g. Global_id for the "IHEC" document (from example 3).
    3. Multiple **collection** object, one for each GSuite, named using Galaxy name/filename
    4. **collection->local_id** is the dataset URI for the GSuite file, including the hostname of the Galaxy instance where the GSuite recides
    5. **collection->source_repo_url** should not be used
    6. **track->orig_coll_ref** refers to the collection->global_id for the original document queried, for each track. Could be e.g. "ENCODE" or "NIH Roadmap" if the derived from the IHEC document (from example 3).