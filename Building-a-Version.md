1. update master branch after pushing there from dev
2. `npm install` `npm update` to be certain
3. `gulp patternlab:version` to confirm what you expect
4. `gulp patternlab:serve` to make sure it runs
5. copy contents of directory, EXCLUDING 
 * `.git/`
 * `.github/`
 * `patternlab.json` if it exists
 * AFTER WDD, exclude `node_modules/`
6. move to a separate directory
7. test from new directory
8. zip
9. upload to draft release