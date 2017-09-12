After building the project, go on the `cdn` S3 bucket and update it like this:
- replace the `datacamp-light-latest.min.js` at the root level of the bucket by this file `dist/datacamp-light-latest.min`.
- add the `dist/script-*.js` and `dist/style-*.css` under the `dcl` folder.

Then invalidate the cache on cloudfront using these parameters:
```
dlc/*
datacamp-light-latest.min.js
```