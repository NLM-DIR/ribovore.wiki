Short-term:
- 12.06.18: add group I and II intron models and searches

- 12.06.18: make following behavior optional: take as input an expected classification file (that either lists per sequence or just a single classification) and only fail seqs that are certainly not in that classification (e.g. if expected classification is bacterial but chloroplast model gets highest hit, but bacterial model is still a really good score, then pass the sequence). This may be difficult to implement since I only keep top two model scores, I'll need to know the expected classification while I'm parsing the tblout files.

- rework models and modelinfo file: shouldn't need each individual model file, hopefully can put riboaligner model names into ribotyper model info file, so we only need 1 modelinfo file

- ribotrainer.pl: determines per-position statistics for each model, including 'probability' each position/region is included in HMM alignment if at terminii and interal (2 separate calculations)
For each model, determine the average score per position for both HMM and CM and then enforce 'low score thresholds' based on the model position span of the hit and the average score for that span. Examples of low scores that should go away are listed as the 10 submitter errors in SUB2733328 in /panfs/pan1/infernal/notebook/17_0614_ribo_gpipe_implementation/00LOG.txt on 6/19/17.
To use when classifying gap types, as a way of determining which model regions are expected to be missed when there are multiple hits:
Idea for generating empirical probability distribution that each RF position is 'missed' (not contained within a hit) by ribotyper: emit N sequences (probably unaligned, but aligned would be faster but less appropriate), align them to the model, run ribotyper on them (or the equivalent algorithm) and count how many times each position is and is not included in the resulting set of alignments (1 or more). If N is high enough this gives a probability of each position being counted. I don't think there's an easy way to get this analytically like with QDB. (This isn't just the expected occupancy because we're interested in finding out which positions are likely to be skipped in a sequence where there are more than 1 hits.)

- new idea of something to calculate and/or FAIL upon: longest string of negative scoring emissions, sequences like KC479683.1 should be flagged by this (see comparison to JN940969.1). Maybe ribotrainer can deal with this somehow: expected score for all given positions, then calculate the largest region that is below expected score???

Major, longer term, things:

1. add --genome option for allowing multiple hits, should eliminate detection/reporting of some unexpected_features; current assumption is that each sequence has at most 1 RNA

2. For multiple hits it might be a good idea to differentiate gaps at the beginning/ends of the alignments (terminal gaps) from internal gaps in the middle of the alignment. >X nucleotides not covered by a hit alignment at the beginning or end may be a sign of a problematic sequence, or it could be an intron at beginning or end of sequence. It would be difficult to differentiate these two possibilities, you could use insert frequency at each position, or make a sequence problematic if >x nucleotides uncovered at beginning AND end.


4. Add a third round of searches using a CM for sequences that have >=1 unexpected feature (or >=1 of a subset of unexpected features, e.g. MultipleHits, LowScore, LowCoverage, (maybe more))

5. Consider having different entropy-weighted models for second stage with default settings (HMM based), either with default entropy weighting from the CM or something between that and --enone. I think this may reduce splitting of long hits into multiple hits.

6. Consider parsing alignments, for detecting inserts in HMM mode, and inserts and ELs in CM alignment mode, would require I keep cmsearch output in memory... not sure if it's worth it.

7. An idea for identifying repeated regions (duplicate regions) that are currently missed by the tool (see Barbara's email 5/16/18, and KM213671.1 which has a repeat from 545..590 and 585..630: when in normal mode (HMM alignment) for all inserts of length > N (20?) or (possibly) regions with very low posterior probability, extract the region and name it in a specific way that includes the model positions it spans, search it again, get results and see if make sense with respect to original model span, or if they indicate a problem with the sequence. You might even be able to do this with CM alignments, with ELs in addition to inserts. If this worked with CM alignments, then it would address one of the problems with CM alignment - that they allow 'bad' sequence to be incorporated into the main alignment in an EL or something like that.

Completed TODOs:
[3b0400f] COMPLETED Simplify detection of best hit to the way that cmsearch_deoverlap does it.
[330cf73]ish, July 5, 2018 COMPLETED: port output file handling from dnaorg to ribotyper and use in ribosensor and ribotyper (epn-ofile.pm integration)
[84b4969] subdividing multiple-hits into multiple categories
[bd2bd32] July 18, 2018- modify DuplicatedRegion output message to include regions of sequence involved in the two duplicated regions
--
v0.30 (and slightly earlier) brings in:
- add option to skip model span table creation
- ribosensor: remove unnecessary output files by default
- ribodbmaker: fix .pass.mdlspan.survtbl file so it includes sequences that FAIL only due to mdlspan, as well as all passing seqs
- add model training alignments
- to save disk space: if --keep not used, pipe cmsearch output to /dev/null, will have to update ribo_RunCmsearchOrCmalign{Wrapper,}() to deal with this, though
- have all scripts that accept -p somehow collect and sum CPU time and report that so we know exactly how much CPU time was spent by all workers, instead of just by the main process.
--
v0.33 (or thereabouts) brings in:
- ribosensor: incorporate -p option int
