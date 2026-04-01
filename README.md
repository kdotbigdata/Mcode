# Mcode
M code I found useful for data cleaning in Power Query

Codex prompt 
Write complete Power Query M code starting from #"Previous Step" for a table with column [Raw].

Create these new columns:
- PrefixKey
- displayname
- sortrank

Rules:
- PrefixKey is only the leading prefix before the first alphabetic letter.
- PrefixKey may contain digits, hyphens, and spaces, but should be normalized by trimming and removing internal spaces.
- displayname starts at the first alphabetic letter and includes the rest of the string.
- Numbers later in the displayname must not be included in PrefixKey.
- sortrank must be based on PrefixKey in proper hierarchical numeric order, so 2-2 sorts before 2-10.

Examples:
"1- apple" => PrefixKey=1-, displayname=apple, sortrank=1
"2-1 grape" => PrefixKey=2-1, displayname=grape, sortrank=2
"2-2 peach" => PrefixKey=2-2, displayname=peach, sortrank=3
"3 pear" => PrefixKey=3, displayname=pear, sortrank=4
"2-1 grape 7" => PrefixKey=2-1, displayname=grape 7, sortrank=2
"1 -1 pear" => PrefixKey=1-1, displayname=pear

Requirements:
- Use Text.PositionOfAny to find the first letter.
- Parse prefix and displayname from that split point.
- Build a distinct PrefixKey lookup.
- Create padded sortable hierarchical text from PrefixKey.
- Sort and add index column as sortrank.
- Merge sortrank back.
- Keep all original columns.
- Return final working M code with comments.
