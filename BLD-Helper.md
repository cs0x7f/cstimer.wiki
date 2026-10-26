# Introduction

This is a tool developed for blindfolded solvers. It currently has two main functions:
1. Generating scrambles for states that meet specific conditions
2. Showing the encoding

# Scramble

If you want to practice specific states, this tool can generate such scrambles for you. The currently supported filters and how to use them are described below.
1. **Parity**: To the left of "Corner" there is an option to select the parity of the permutation (as we know, the permutation parity of the edges and that of the corners are always the same).
2. **Buffer piece**: In the "buffer" line you can select the buffer piece, and also select the state of the buffer piece. "any" means any state, "ok" means solved, "flip" means flipped in place, "move" means part of a cycle, and "not ok" means not solved.
3. **Fixing the state of some pieces**: In the "fixed" line you can specify the state of certain pieces (solved or flipped in place). Entering a piece name here means that the piece is solved; adding "+" after the name means that the piece is flipped in place. For example, "ULB UFR DBL+" means that ULB and UFR are solved and that DBL is flipped in place. Note that this option does not apply to the buffer piece. Also, piece names must be consistent with the naming used by the buffer piece, otherwise they will not be recognized.
4. **Number of pieces flipped in place**: In the "flip" line you can specify the range of the number of pieces that are flipped in place. Pieces flipped in place here do not include the buffer piece.
5. **Number of small cycles**: In the "ex-cyc" line you can specify the range of the number of small cycles. Here "small cycles" refers to the number of all cycles that do not contain the buffer piece. In particular, a piece flipped in place is not considered a cycle.
6. **Encoding length**: In the "#codes" line you can specify the range of the encoding length. Here the encoding length only counts the codes for all cycles and excludes pieces flipped in place.
7. **Showing the probability of a state that meets the filter conditions**: In the "probs" line you can check the probability of such a state after setting the filter conditions. If this probability is particularly small (< 1e-8), the number of states that meet the conditions is displayed instead.

When you have finished filtering, change the scramble type to "3x3x3 => BLD Helper". If you modify the filter conditions, you need to click "Next Scramble" manually to generate a scramble that meets the conditions.

# Encoding

This part calculates the complete blindfold encoding (including pieces flipped in place and small cycles) based on the selected buffer piece. The encoding here is not necessarily reasonable (especially the handling of pieces flipped in place) and is for informational purposes only. You can set up your encoding table in Scheme: just enter the code of each sticker in the order UFR UFL UBL UBR DFR DFL DBL DBR UR UF UL UB DR DF DL DB FR FL BL BR.


# 介绍

这是为盲拧玩家专门开发的小工具，目前主要有两个功能：
1. 打乱出满足特定条件的状态
2. 显示编码

# 打乱功能

如果你想针对特定的状态进行突击练习，这个工具可以帮你生成这样的打乱。目前支持的筛选项及用法说明如下。
1. **奇偶性**：在“Corner”的左边有一个选项，可以选择置换的奇偶性（我们知道棱块和角块的奇偶性永远是一样的）。
2. **缓冲块**：在“buffer”行，你可以选择缓冲块，同时也可以选择缓冲块的状态。“any”表示任意，“ok”表示已还原，“flip”表示原地翻转，“move”表示在某个循环里，“not ok”表示未还原。
3. **固定一些块的状态**：在“fixed”行，你可以指定某些块的状态（还原或原地翻转）。这里直接填块的名称，表示这个块已还原；如果在名称后加上“+”，表示这个块原地翻转。例如“ULB UFR DBL+”表示 ULB 和 UFR 两个块已还原，DBL 原地翻转。需要特别注意，这个选项对缓冲块无效。另外，块的名称必须与缓冲块的选项一致，否则将无法识别。
4. **原地翻转块的数量**：在“flip”行，你可以指定原地翻转块的数量范围。这里原地翻转的块不包括缓冲块。
5. **小循环数量**：在“ex-cyc”行，你可以指定小循环的数量范围。这里小循环指的是所有不包含缓冲块的循环的数量。特别地，原地翻转不计为循环。
6. **编码长度**：在“#codes”行，你可以指定编码长度的范围。这里的编码长度只包含所有循环的编码，不包含原地翻转的块。
7. **显示满足筛选条件的状态概率**：在“probs”行，你可以查看填写筛选条件后这样的状态出现的概率。如果这个概率特别小（<1e-8），会直接显示满足条件的状态数。

完成筛选以后，请将打乱类型改成“3x3x3 => 盲拧助手”。如果修改了筛选条件，需要手动点击“下一个打乱”生成满足条件的打乱。

# 编码功能

这一部分可以根据指定的缓冲块计算完整的盲拧编码（包括原地翻转块和小循环）。这里的编码不一定合理（特别是对原地翻转块的处理），仅供参考。你可以在 Scheme 里设置你的编码表，只需要按照 UFR UFL UBL UBR DFR DFL DBL DBR UR UF UL UB DR DF DL DB FR FL BL BR 的顺序输入每一个面的编码即可。