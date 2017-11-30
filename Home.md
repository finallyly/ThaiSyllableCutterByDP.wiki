Welcome to the ThaiSyllableCutterByDP wiki!
Here we treat the Thai syllable cutter problem as a word breaker problem<br>
we use the syllables from training corpus as words with frequency stats from the corpus<br>
we use unigram word graph and  two strategies, that is max prob and min term. the accuracy is 66.64% and 91.61% respectively<br>
according to freq stat ,single unicode syllable will tend to have more weight, so for max prob approach, they segment towards single unicode syllable. like the following example <br>
groundtruth\t  maxprob_approach<br>
กำ#ลัง	ก#ำ#ลัง<br>
ก#ระ#สับ#ก#ระ#ส่า#ย	ก#ระ#สับ#ก#ระ#ส่#า#ย<br>
จ้#อ#ง	จ#้#อ#ง<br>
I use the word breaker program  I once write for sogou company, so I didn't put here <br>