# Indexing Contents for Similarity Queries
## Using the index
To index content, we calculate its TikaTLSH ahd SHA256 hashes, then feed them into the index. The index creates a "document" for each TikaTLSH-SHA256 hash pair. Each document contains a SHA256 hash and a representation of the TikaTLSH hash (the representation is a point in a 128-dimensional space; this high-dimensional space allows us to search for nearby points; this is discussed later).

[[sha256-tikatlsh-lucene-document/fig1.png]]

Here's an example of an index with three SHA256-TikaTLSH pairs indexed

[[sha256-tikatlsh-lucene-document/fig2.png]]

We can use this index at least in two ways:
1) Give it a SHA256 hash and ask for e.g. the SHA256 hashes of the 10 most similar contents
	- Internally, it will look up the tokenized TikaTLSH for the SHA256 hash, look for similar TikaTLSH hashes, then look up their associated SHA256 hashes
2) Give it a TLSH hash and ask for e.g. the SHA256 hashes of all contents that are "very similar"
	- Internally, it will tokenize the TLSH hash, look for similar TikaTLSH hashes, then look up their associated SHA256 hashes

## Tokenization
A TLSH hash must be tokenized before it is indexed. Turning the hash into a set of tokens and saying "all of these tokens belong to the same hash" allows the index to find TLSH hashes that share the same terms (tokens are occurrences of terms, i.e. a term paired with a TLSH hash).

TLSH hashes are 64-character hexadecimal strings, where each character represents two "bins" (each bin is 2 bits; there are 128 total bins in each hash). Tokenization extracts the value for each bin from the TLSH hash, also preserving the position of the bin.

[[sha256-tikatlsh-lucene-document/fig3.png]]

## Finding similar contents

The set of tokens extracted from the TLSH is then indexed and grouped (right now, the index does not preserve the original TLSH, just the "document" it came from. The document also contains an associated SHA256 hash, so by associating tokens with documents rather than TLSH hashes, SHA256 hashes are transitively associated with tokens). Below is an example of a TLSH hash being tokenized, then indexed.

[[sha256-tikatlsh-lucene-document/fig4.png]]

Here's an example of indexed tokens for two TikaTLSH hashes.

[[sha256-tikatlsh-lucene-document/fig5.png]]


(As I understand it) When queried for similar hashes, the index looks up the documents that have been mapped to the terms in the query and computes their similarity scores according to the number of terms they share. So, documents that don't share any of the terms are not considered in the search. The results are in the form of a list of documents and their similarity scores in descending order. The index can tell us the SHA256 hash for each document. Note that the scores in the figure are not computed using the published TLSH scoring algorithm.

[[sha256-tikatlsh-lucene-document/fig6.png]]


## Computing a TLSH hash
Coming soon.

For now, refer to the paper on TLSH. Sections II and III provide a fairly concise explanation of how TLSH hashes are computed and compared.
- TLSH paper: https://github.com/trendmicro/tlsh/blob/master/TLSH_CTC_final.pdf
- TLSH GitHub: https://github.com/trendmicro/tlsh

Also see an example on finding similar TLSH hashes with ElasticSearch: [[TLSH-Example]]