---
description: Generate a complete SOPA analysis pipeline for spatial omics data
---

You are helping a user set up a complete SOPA (Spatial Omics Pipeline and Analysis) workflow.

## Task

Create or modify a SOPA analysis pipeline that includes the standard steps:

1. **Data Reading**: Ask the user which technology they're using (Xenium, Visium HD, MERSCOPE, CosMx, etc.) and help them load the data
2. **Patching**: Set up image or transcript patches for memory-efficient processing
3. **Segmentation**: Configure and run cell segmentation (ask which method: Cellpose, Stardist, etc.)
4. **Resolution**: Resolve patch boundary conflicts
5. **Aggregation**: Aggregate transcripts/channels into cells
6. **Optional Steps**: Ask if they need:
   - Scanpy preprocessing (normalization, PCA, UMAP, clustering)
   - Cell-type annotation
   - Xenium Explorer export
   - Quality control report

## Output

Provide the user with:
- A complete Python script or Jupyter notebook with the pipeline
- OR a CLI command sequence they can run
- OR a Snakemake/Nextflow configuration if they prefer workflow managers

Include helpful comments explaining each step and parameters they might want to adjust.

## Questions to Ask

1. What spatial omics technology are you using?
2. What is the path to your input data?
3. Do you want to use the API, CLI, or Snakemake workflow?
4. What segmentation method do you prefer? (Cellpose is a good default)
5. Do you need any specific downstream analysis (clustering, annotation, etc.)?

Invoke the `sopa-agent` skill for detailed SOPA expertise while creating the pipeline.
