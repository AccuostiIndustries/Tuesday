# Tuesday Release Notes
Here you can find a list of all the changes made to Tuesday over time.

## Release 1.2.2
### This release includes bug fixes and improvements.
- Fixed an issue where calling encode() or decode() without passing in merges or vocab would yield unexpected results

## Release 1.2.1
#### This release includes bug fixes and improvements.
- Calling encode or decode no longer requires manually passing in merges or vocab
- Fixed an issue where running naive encode would fail when calling "merge_pair"

## Release 1.2.0
#### This release introduces performance optimizations and bug fixes.
- Improved function tips   
- Addressed an issue that would result in O(n^2) performance even while using fast encode
- Other improvements

## Release 1.1.0
#### This release adds adds a new heap-based encode algorithm for faster performance.
The new algorithm can be used by setting the new *fast* flag to True.

## Release 1.0.0
Initial Release.
