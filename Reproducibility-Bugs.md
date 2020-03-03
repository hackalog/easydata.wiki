Every time we encounter a reproducibility related bug/issue (in our attempts to reproduce others' work), we'll document it here. To the best of our abilities. 

## Documentation/Process bugs
* README doesn't tell me where to start. 
* Ran notebooks out of order. No indication of where to start, or where to go next.
* "We'll overwrite our variable (which is generally bad) in order to save on code reuse from the last notebook."
* Copied notebooks for code reuse, instead of generalizing to functions/module
* Markdown cell(s) copied and wrong. (comments in copied notebooks that weren't updated)
* Markdown cell(s) copied and wrong. (comments in copied notebooks that weren't updated)
* Markdown cell(s) copied and wrong. (comments in copied notebooks that weren't updated)
* Only way to check if I got the same results was to compare against outputs in the original notebook and images (but the images didn't match because of randomness)

## Licenses
* No data license.
* No repo license. Continued with expressed permission.

## Environment Reproducibility
* Chicken and egg issue with environments. No environment.yml file or the like. (Even if there are some instructions in a notebook).
* Versions not pinned. E.g. uses a dev branch without a clear indication of when it became released.

## Hidden State/Notebook non-linearity
* Variable undefined. (Hidden state error, cells run out of sequence, copy notebook error?)

## Randomness
* Fixed random seed, different result. This time, different results on different architectures.
* No fixed random seed

## Data
* No data versioning/hash. No way to tell if the data changed since it was originally accessed.





