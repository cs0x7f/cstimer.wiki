# Introduction

This is a tool developed for blindfold solvers, and currently there are two main functions
	1. Scramble to states that meet specific conditions
	2. Show encoding

# Scramble

If you want to do exercises for specific states, this tool can help you generate such scrambles. The currently supported filter items and usage are described below.
1. Parity
	To the left of "Corner" there is an option to select the parity of the permutation (we know that the parity of edges and that of corners are always the same)
2. Buffer block
	In the "buffer" line, you can select the buffer block, and you can also select the state of the buffer block. "any" means any states, "ok" means solved, "flip" means flipped in place, "move" means in a loop, "not ok" means not solved.
3. Fixed the state of some blocks
	In the "fixed" line, you can specify the state of certain blocks (solved or in-place flip). The name of the block is directly filled in here, indicating that the state of the block is solved. If you add "+" to the name, it means that the state of the block is flipped in place. For example, "ULB UFR DBL+" means that the "ULB" and "UFR" blocks are solved, and the DBL is flipped in place. It is important to note that this option has no effect on the buffer block. In addition, the name of input blocks must in "URF" "UFL" "ULB" "ULB" "UB" "UF" "UL" "DL" "DB" "FR" "FL" "BL" "BR" "BR", otherwise it will not be recognized.
4. The number of in-place flip blocks
	In the "flip" line, you can specify the range of the number of in-place flip blocks. Blocks flipped in place here do not include buffer blocks.
5. The number of external cycles
	In the "ex-cyc" line, you can specify the range of the number of external cycles. The external cycles here means the number of all cycles that do not contain the buffer block. In particular, flipping in place is not considered a cycle.
6. Encoding length
	In the "#codes" line, you can specify the range of the length of encoding. Here the encoding length only includes encoding all cycles, excluding all in-place flipped blocks.
7. Displays the probability of a state that meets the filter conditions
	In the "probs" line, you can check the probability of such a state after filling in the filter conditions. If this probability is particularly small (< 1e-8), the number of states that meet the condition will be directly displayed.

# Encoding

This part calculates the complete blindfold encoding (including in-place flip blocks and small loops) based on the specified buffer block. The coding here is not necessarily reasonable (especially the handling of in-place flip blocks) is for informational purposes only. You can set up your encoding table in Scheme, just enter the encoding of each surface in the order of URF UFL ULB ULB UB UF UL DL DB FR FL BL BR BR.