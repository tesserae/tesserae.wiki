Structure of the Tesserae Index
-------------------------------
For those interested in the internal workings of Tesserae, let's talk about the files created by our previous call to add_column.pl. For a given text, in the following example the Aeneid, a new folder is generated inside the directory "tesserae/data/v3/la/". This folder, "vergil.aeneid/" will contain the following files once add_column.pl is finished.

vergil.aeneid.token
vergil.aeneid.line
vergil.aeneid.phrase
vergil.aeneid.index_word
vergil.aeneid.freq_stop_word
vergil.aeneid.freq_score_word

Tesserae compares two texts by creating an index for each feature. The most basic feature, which must be indexed before any others, is the exact word, and its index is labelled with the file designation 'index_word.' Tesserae indexes function the same way as the index of a textbook. A textbook's index lists important subjects along with all the locations in the book where those subjects are found. In the case of the exact word matching, the Tesserae index lists every distinct word in a given text, and under those headings it lists all of the locations where the word in question word can be found. In technical terms, the index is a Perl hash whose keys are word forms and whose values are arrays of line ID numbers. In practical terms, it's essentially a concordance for the text.

For example the file 'vergil.aeneid.index_word' contains the following list of line ID numbers for the exact word 'animaeque':

'animaeque' = [40965,79679,99983];

A word about line ID numbers. Because page numbers don't make much sense in an electronic context, Tesserae and other digital search tools use the canonical location numbers to identify distinct places in the text. In the case of poetry these canonical locations refer to a single line, e.g. "Aeneid 1.13" for the thirteenth line of the first book of the Aeneid. But because some sentences in poetry span multiple lines, and because a single canonical location can contain multiple sentences (especially in prose), Tesserae also divides up a text into a series of phrases based on 'sense pauses' (the punctuation marks ;:.!?). The file with the '.line' designation is a table of internal line ID numbers for the text and the corresponding canonical location number, along with a list of the tokens which appear in that line. The same basic thing is true for '.phrase' files, except that in addition to a list of corresponding tokens, the phrase table includes a list of corresponding line numbers as well.

A concrete example may help clarify. Internally, add_column.pl assigns a sequential ID number to every token, line, and phrase in the text you process. The files designated '.token,' '.line,' and '.phrase' record these assignments.

The file '.token' is a Storable binary file which stores a Perl array. The indexes of this array are the token ID numbers assigned to each token in the text. The values of each position in the array are anonymous hashes which stoe information about that particular token. As an example, the first array address in vergil.aeneid.token looks like this:
<code>
$VAR1 = {
          'FORM' => 'arma',
          'PHRASE_ID' => 0,
          'LINE_ID' => 0,
          'TYPE' => 'WORD',
          'DISPLAY' => 'Arma'
        };
</code>
The 'LINE_ID' variable defines the array address in the 'vergil.aeneid.line' file which contains more complete information about this particular line. This file also consists of a Storable Perl array whose addresses consistitute ID numbers. The first address in this array looks like this:
<code>
$VAR1 = {
          'LOCUS' => '1.1',
          'TOKEN_ID' => [
                          0,
                          1,
                          2,
                          3,
                          4,
                          5,
                          6,
                          7,
                          8,
                          9,
                          10,
                          11,
                          12,
                          13,
                          14
                        ]
        };
</code>
The '.freq_stop_word' and '.freq_score_word' files are tab-separated tables which contain wordcounts for the given text. These files are used in generating stoplists and in scoring. When additional features like stems and synonyms are added through add_col_stem.pl, additional indexes and frequency files appear in this folder. Their format is identical to the format of the files described above.