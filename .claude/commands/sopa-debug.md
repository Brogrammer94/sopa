---
description: Debug SOPA analysis issues and troubleshoot common problems
---

You are helping a user debug issues with their SOPA (Spatial Omics Pipeline and Analysis) workflow.

## Task

Help the user diagnose and fix problems with their SOPA analysis. Common issues include:

### Segmentation Issues
- Poor segmentation quality
- No cells detected
- Over-segmentation or under-segmentation
- Memory errors during segmentation

**Debugging steps**:
1. Check DAPI/nuclear staining quality
2. Verify patch size and overlap settings
3. Adjust Cellpose parameters (diameter, flow_threshold, cellprob_threshold)
4. Check if image normalization is needed
5. Try different segmentation methods

### Aggregation Issues
- Low cell counts
- Missing genes/transcripts
- Zero or very low expression values

**Debugging steps**:
1. Check `min_transcripts` parameter (might be too high)
2. Verify transcript coordinates are in same space as segmentation
3. Check gene column name in transcript data
4. Ensure cells and transcripts overlap spatially

### Memory Issues
- Out of memory errors
- Slow processing

**Debugging steps**:
1. Reduce patch size
2. Increase patch overlap (but this uses more memory)
3. Use Dask for lazy loading
4. Process fewer channels at once
5. Use transcript-based patching instead of image-based

### Data Loading Issues
- Cannot read data files
- Missing expected files
- Format incompatibility

**Debugging steps**:
1. Verify technology-specific file structure
2. Check file permissions
3. Ensure all required files are present
4. Try using the CLI `sopa convert` command first

## Approach

1. **Ask the user** to describe the issue and provide error messages
2. **Examine** relevant code or configuration files
3. **Check** SOPA installation and dependencies
4. **Provide** specific solutions with code examples
5. **Test** fixes if possible

Invoke the `sopa-agent` skill for detailed SOPA expertise while debugging.
