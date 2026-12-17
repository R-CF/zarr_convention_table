### Why isn't row count a property?

It is fully recoverable from the shape of any row-aligned column node, less the
number of rows marked as deleted in the deletion vector, if any. Storing it
separately would create a value that could silently disagree with the arrays it
is supposed to describe.

### Why do `linestring` and `polygon` require a sub-group, but `nullable` and `categorical` usually don't?

For `nullable`/`categorical`, the row count is always N — a sentinel value or an
inline category list can express the column's structure inside a plain array of
length N, and the sub-group form is only needed when that array-level metadata
becomes impractical (very large category sets, no safe sentinel). For
`linestring`/`polygon`, the number of *vertices* per row varies, so there is no
value of N-length array that represents a row's geometry without either padding to
the longest row (wasteful) or an offset array pointing into a shared, 
non-row-aligned coordinate buffer. The offset array is not an optional convenience
there — it's the only representation that is both exact and non-wasteful. A fixed 
(not variable) number of values per row, in contrast, never needs a sub-group at all 
— see [table:encoding-type](README.md#tableencoding-type).

### Why doesn't chunk alignment apply to `geom_offsets`?

`geom_offsets` has length N+1, not N, because it stores boundaries between rows
rather than one value per row. The chunk-alignment guarantee (`read chunk i on
every column and get the same rows`) is defined in terms of N-length arrays; an
N+1-length array can't share that chunk grid by construction. Readers needing row
*i*'s geometry read `geom_offsets[i]` and `geom_offsets[i+1]` (a cheap, small
lookup — offset arrays are typically small enough to read in full) and use those
to slice into `coords`, rather than relying on chunk-position correspondence.

### How does this relate to the AnnData DataFrame on-disk encoding, or the STAC `table` extension?

See [Prior Art](README.md#prior-art). Where this convention overlaps with STAC, it reuses
STAC's field names and semantics: `table:columns` mirrors STAC's
list of column objects shape; `table:type`/`table:description` mirror STAC's `type`/
`description` column object fields; `table:primary_geometry` is adopted directly.
This convention adds `node` to the column object (STAC has no equivalent, since
STAC does not describe a Zarr group of per-column nodes) and adds `table:index`
(STAC has no row-index concept). `table:row_count` from the STAC extension is not
part of this convention (see above).

### Why does `table:encoding-type` live on the column, and `table:columns` only hold name/node?

To keep a single source of truth for each piece of metadata. If column type or
encoding information were duplicated into the group's `table:columns` list *and*
onto the column node's own attributes, the two could drift out of sync. Keeping
`table:columns` purely structural (which node backs which column name) and all
descriptive/encoding metadata on the column itself avoids that.
