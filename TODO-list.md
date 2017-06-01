TODO:
1. port output file handling from dnaorg to ribotyper and use in ribosensor and ribotyper

2. add --genome option for allowing multiple hits, should eliminate detection/reporting of some unexpected_features; current assumption is that each sequence has at most 1 RNA

3. Idea for subdividing multiple-hits into multiple categories based on
the lengths of the 'model-gap' and the 'sequence-gap'. First, I'd need
to put the hits in order, then for the region between each two hits,
determine:
'model_gap' - number of model positions missing between end of hit1
              and beginning of hit2
'sequence_gap' - number of sequence positions (nts) missing between end
                 of hit1 and beginning of hit2

There are 4 cases worth differentiating:

case 1: possible intron:
        model_gap <= X1 and sequence_gap >  Y1

case 2: 'large' insert:
        model_gap <= X1 and sequence_gap <= Y1

case 3: model deletion (misassembly?):
        model_gap > X1 && sequence_gap <= Y2

case 4: nonhomologous region (misassembly?):
        model_gap > X1 && sequence_gap > Y2

Guesses for default values
X1: 10
Y1: 30
Y2: 10

4. For multiple hits it might be a good idea to differentiate gaps at the beginning/ends of the alignments (terminal gaps) from internal gaps in the middle of the alignment. >X nucleotides not covered by a hit alignment at the beginning or end may be a sign of a problematic sequence, or it could be an intron at beginning or end of sequence. It would be difficult to differentiate these two possibilities, you could use insert frequency at each position, or make a sequence problematic if >x nucleotides uncovered at beginning AND end.